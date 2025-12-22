pipeline {
  agent any

  tools {
    maven 'Maven-3.6.2'
    jdk   'OpenJDK8'
  }

  options {
    timestamps()
    disableConcurrentBuilds()
  }

  environment {
    MAVEN_SETTINGS_FILE_ID = 'artifactory-maven-settings'

    // Artifactory URLs (container DNS "artifactory" as in your logs)
    ARTIFACTORY_BASE_URL   = 'http://artifactory:8081/artifactory'
    ARTIFACTORY_RELEASE_REPO  = 'libs-release-local'
    ARTIFACTORY_SNAPSHOT_REPO = 'libs-snapshot-local'
  }

  stages {

    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    // Testing rule: Only main branch goes through CI. Other branches are ignored.
    stage('Guard: testing only main') {
      when {
        not { anyOf { branch 'master'; branch 'main' } }
      }
      steps {
        script {
          echo "Testing CI rule: ignoring branch '${env.BRANCH_NAME}'. Only 'main' branch runs CI."
          currentBuild.result = 'NOT_BUILT'
        }
      }
    }

    stage('Main: Build, Integration & Publish') {
      when { anyOf { branch 'master'; branch 'main' } }
      steps {
        withCredentials([
          usernamePassword(
            credentialsId: 'artifactory-jenkins',
            usernameVariable: 'ARTIFACTORY_USERNAME',
            passwordVariable: 'ARTIFACTORY_PASSWORD'
          )
        ]) {
          configFileProvider([
            configFile(fileId: "${MAVEN_SETTINGS_FILE_ID}", variable: 'MAVEN_SETTINGS')
          ]) {
            script {
              echo "=== Main branch: build + integration tests + publish ==="
              
              // Build simulator
              sh '''
                set -euo pipefail
                echo "=== Building simulator ==="
                mvn -s "${MAVEN_SETTINGS}" -U clean package
              '''

              // Run integration tests with telemetry and analytics from Artifactory
              runSimulatorWithTelemetryAndAnalytics(env.MAVEN_SETTINGS)

              // Publish to Artifactory
              echo "=== Main branch: publish simulator to Artifactory (skip tests) ==="
              sh '''
                set -euo pipefail
                mvn -s "${MAVEN_SETTINGS}" -U deploy -DskipTests
              '''
            }
          }
        }
      }
    }
  }
}

/* ================= FUNCTIONS (below pipeline) ================= */

// Run simulator with telemetry and analytics from Artifactory
// Note: tests-full.txt is in the same repo, so we just copy it
def runSimulatorWithTelemetryAndAnalytics(String mavenSettingsPath) {
  sh """
    set -euo pipefail

    echo "=== Preparing integration tests ==="
    
    # Copy tests-full.txt to tests.txt (simulator requirement)
    cp -f tests-full.txt tests.txt
    echo "Using test suite: tests-full.txt"

    # Build simulator (already done, but ensure JAR exists)
    SIMULATOR_VERSION=\$(mvn -q -s "${mavenSettingsPath}" -DforceStdout help:evaluate -Dexpression=project.version)
    SIMULATOR_ARTIFACT=\$(mvn -q -s "${mavenSettingsPath}" -DforceStdout help:evaluate -Dexpression=project.artifactId)
    SIMULATOR_JAR="target/\${SIMULATOR_ARTIFACT}-\${SIMULATOR_VERSION}.jar"

    if [ ! -f "\${SIMULATOR_JAR}" ]; then
      echo "ERROR: Simulator JAR not found: \${SIMULATOR_JAR}"
      exit 1
    fi

    echo "Simulator JAR: \${SIMULATOR_JAR}"

    # Download telemetry and analytics from Artifactory
    rm -rf deps
    mkdir -p deps

    echo "=== Downloading telemetry and analytics from Artifactory ==="
    mvn -s "${mavenSettingsPath}" -U dependency:copy -Dtransitive=false \\
      -Dartifact=com.lidar:telemetry:99-SNAPSHOT:jar \\
      -DoutputDirectory=deps

    mvn -s "${mavenSettingsPath}" -U dependency:copy -Dtransitive=false \\
      -Dartifact=com.lidar:analytics:99-SNAPSHOT:jar \\
      -DoutputDirectory=deps

    TELEMETRY_JAR=\$(ls -1 deps/telemetry-*.jar | head -n 1)
    ANALYTICS_JAR=\$(ls -1 deps/analytics-*.jar | head -n 1)

    if [ -z "\${TELEMETRY_JAR}" ] || [ -z "\${ANALYTICS_JAR}" ]; then
      echo "ERROR: Could not find telemetry or analytics JARs"
      ls -la deps || true
      exit 1
    fi

    echo "=== Using JARs ==="
    ls -la "\${SIMULATOR_JAR}" "\${TELEMETRY_JAR}" "\${ANALYTICS_JAR}"

    echo "=== Verifying tests.txt exists (simulator requirement) ==="
    test -f "${WORKSPACE}/tests.txt"

    echo "=== Running simulator (integration tests) ==="
    java -cp "\${SIMULATOR_JAR}:\${TELEMETRY_JAR}:\${ANALYTICS_JAR}" com.lidar.simulation.Simulator

    echo "Integration tests PASSED."
  """
}

