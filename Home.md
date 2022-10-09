# coloradoaware

## overview of entire application
A mobile app that will receive push notifications when there is heavy usage on the energy grid that allows people (users of the grid) to respond to this by reducing the amount of energy they currently using if possible.

The backend for this app is cloud native and serverless. We are using a Lambda function to poll an API for data that returns alerts for the Denver, Colorado USA area. The Lambda function is triggered by an AWS Eventbridge event bus scheduled to trigger every hour and subsequently publishes a message to AWS SNS with the alert message and title.

Another Lambda is invoked by this SNS message and pushes a notification out to the users.

## overview of this repo
This repo contains the code for the client mobile application that will receive the push notifications that are sent by the ca-pusher Lambda.

### details of the application
Started with the react native create app scaffold typescript version https://github.com/react-native-community/react-native-template-typescript

SignIn/SignUp with Amazon Cognito

Uses AWS amplify https://docs.amplify.aws/cli/reference/files/
