pipeline {
    agent any

    stages {

        stage('Welcome') {
            steps {
                echo 'Welcome Vinesh to Jenkins Docker CI/CD'
            }
        }

        stage('Checkout') {
            steps {
                echo 'Source code is available in workspace'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Application'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Application Tests'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t vinesh-jenkins-app:v1 .'
            }
        }

        stage('Docker Verify') {
            steps {
                sh 'docker images'
            }
        }
    }
}
