pipeline {
	agent any 
	stages {
		stage('Checkout') {
			steps {
				checkout scm
			}
		}
		
		stage ('Build') {
			steps {
				sh 'mvn clean compile'
			}
		}
		stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
	}
	post {
        success {
            echo '✅ PR build successful'
        }
        failure {
            echo '❌ PR build failed'
        }
    }
}