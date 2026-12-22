
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Checking Python application'

                // To find Python path, run: py -0p in CMD ,https://pinggy.io/

                bat '"C:/Users/sures/AppData/Local/Python/pythoncore-3.15-64/python.exe" -m py_compile app.py'
            }
        }

        stage('Test') {
            steps {
                echo 'Executing automated tests'

                bat '"C:/Users/sures/AppData/Local/Python/pythoncore-3.15-64/python.exe" -m unittest app'
            }
        }

        stage('Run Application') {
            steps {
                echo 'Running Python application'

                bat '"C:/Users/sures/AppData/Local/Python/pythoncore-3.15-64/python.exe" app.py'
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline completed successfully'
        }

        failure {
            echo 'CI Pipeline failed'
        }
    }
}
