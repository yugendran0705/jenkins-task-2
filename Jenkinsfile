pipeline {
    agent any

    parameters {
        string(
            name: 'ENVIRONMENT',
            defaultValue: 'dev',
            description: 'Choose environment: dev/test/prod'
        )
    }

    stages {
        stage('Initialize') {
            steps {
                echo "Selected ENVIRONMENT = ${params.ENVIRONMENT}"
            }
        }

        stage('Build') {
            steps {
                echo "Building project..."
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying to ${params.ENVIRONMENT}..."
            }
        }
    }

    post {
        always {
            echo "Pipeline completed for environment: ${params.ENVIRONMENT}"
        }
    }
}
