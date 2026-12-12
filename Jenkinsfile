pipeline {
    agent any

    environment {
        IMAGE = 'nodejs-demo-app'
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Build') {
            steps {
                sh 'docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest .'
            }
        }

        stage('Test') {
            steps {
                sh 'docker run --rm $IMAGE:$BUILD_NUMBER npm test'
            }
        }

        stage('Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh '''
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker tag $IMAGE:$BUILD_NUMBER $DH_USER/$IMAGE:$BUILD_NUMBER
                        docker tag $IMAGE:latest $DH_USER/$IMAGE:latest
                        docker push $DH_USER/$IMAGE:$BUILD_NUMBER
                        docker push $DH_USER/$IMAGE:latest
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f jenkins-demo || true
                    docker run -d --name jenkins-demo -p 3001:3000 $IMAGE:latest
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
        success {
            echo 'Pipeline finished successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
