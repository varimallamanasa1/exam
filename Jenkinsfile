pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo "Build Docker Image"
                bat "docker build -t mypython1:v1 ."
            }
        }
        stage('Run') {
            steps {
                echo "Run application in Docker Container"
                bat "docker rm -f mycontainer1 || exit 0"
                bat "docker run -d -p 5000:5000 --name mycontainer1 mypython1:v1"
            }
        }
    }

    post {
        success {
            echo 'pipeline completed successfully!'
        }
        failure {
            echo 'pipeline failed. Please check the logs.'
        }
    }
}