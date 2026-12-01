pipeline {
    agent any

    environment {
        DOCKER_ID = 'suraj88'
        BACKEND = "${DOCKER_ID}/deployment-backend"
        FRONTEND = "${DOCKER_ID}/deployment-frontend"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/surajgopu/nexttrendz.git'
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t $BACKEND:$BUILD_NUMBER ./backend'
                sh 'docker build -t $FRONTEND:$BUILD_NUMBER ./frontend'
            }
        }

        stage('Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        printf '%s' "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push "$BACKEND:$BUILD_NUMBER"
                        docker push "$FRONTEND:$BUILD_NUMBER"
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout'
        }
    }
}