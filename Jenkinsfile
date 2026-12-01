pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo 'Code pulled from GitHub'
            }
        }
        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }
    }
}
