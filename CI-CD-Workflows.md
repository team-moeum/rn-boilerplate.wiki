This repository uses GitHub Actions for automated testing, preview builds, and deployment. Here's an overview of our CI/CD pipelines

## Preview Workflow
Triggers: Pull Request to `feat/**` branch (open/sync)

This workflow automates the preview deployment process for pull requests:

- ✓ Runs CI checks (tests, linting, etc.)
- 🔗 Generates preview URL using EAS Update
- 💬 Posts preview URL as PR comment
- 📢 Sends notification to Slack with preview URL

<br />

## Development: Native Workflow
Triggers: Push(merge) to `main` branch

Handles native builds for development

- 🏷️ Checks for `build-native` label in associated PR
<img width="383" alt="스크린샷 2024-12-23 오후 10 23 20" src="https://github.com/user-attachments/assets/9db5d3a6-a3c1-4037-a92b-7039e2755364" />

- 🛠️ Creates development build if label exists
- 📱 Generates QR codes for iOS and Android
- 📢 Sends QR codes to Slack for team testing

<br />

## Production: Native Workflow
Triggers: N/A

Manages production releases

- 🏷️ Checks for `build-native` label in associated PR
- 📈 Automatically increments version (patch)
- 🏗️ Creates production builds for iOS and Android
- 🚀 Submits builds to App Store and Play Store
- 📢 Sends deployment status to Slack

<br />

## Required Secrets
```
EXPO_TOKEN                   # Expo access token
SLACK_WEBHOOK_URL            # Slack Webhook url
GOOGLE_PLAY_SERVICE_ACCOUNT  # Base64 encoded Google Play service account key
APP_STORE_CONNECT_KEY        # Base64 encoded App Store Connect API key
EAS_PROJECT_ID               # EAS Build Project ID
IOS_BUNDLE_ID                # IOS Bundle ID(a.b.c)
ANDROID_PACKAGE_NAME         # Android Package name(a.b.c)
```

<br />

## Labels
`build-native`: Add this label to PRs that include native code changes requiring a new build

<br />

## Version Management
The production deployment workflow automatically handles version increments

- Increments patch version (e.g., 1.0.0 → 1.0.1)
- Commits and pushes version changes
- Creates git tag for the new version