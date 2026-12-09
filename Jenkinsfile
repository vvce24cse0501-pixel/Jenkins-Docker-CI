
pipeline {
    agent any

    stages {

        stage('1. Checkout Code') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo 'Building Python application'

                bat '"C:\\Users\\sumay\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" app.py'
            }
        }

        stage('3. Verify Docker') {
            steps {
                echo 'Checking Docker installation'

                bat '''
                set "PATH=C:\\Users\\sumay\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;%PATH%"
                where docker
                docker --version
                docker info
                '''
            }
        }

        stage('4. Build & Tag Docker Image') {
            steps {
                echo 'Building Docker image'

                bat '''
                set "PATH=C:\\Users\\sumay\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;%PATH%"
                docker build -t jenkins-docker-app .
                '''
            }
        }

        stage('5. Check Docker Image') {
            steps {
                echo 'Checking created Docker image'

                bat '''
                set "PATH=C:\\Users\\sumay\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;%PATH%"
                docker images
                '''
            }
        }
    }

    post {
        success {
            echo 'Jenkins Pipeline Executed Successfully'
        }

        failure {
            echo 'Jenkins Pipeline Failed'
        }

        always {
            echo 'Pipeline execution completed'
        }
    }
}
