# LeaveWise PH

Intelligent Leave Management for Professionals in the Philippines.

## Getting Started

To get started, take a look at `src/app/page.tsx`.

## Deployment Management

### How to Unpublish
If you need to take the app offline:
1. Go to the [Firebase Console](https://console.firebase.google.com/).
2. Navigate to **Build > App Hosting**.
3. Select your backend and choose **Delete backend**. This stops the app from being served but keeps your code and data safe.

### How to Republish
To put the app back online:
1. Go to **App Hosting** in the Firebase Console.
2. Click **Create Backend**.
3. Link your GitHub repository and follow the setup wizard. Firebase will automatically rebuild and deploy your app.

**Note:** Your Firestore database and Authentication settings are not deleted when you unpublish the app, so your data will persist across republishes.