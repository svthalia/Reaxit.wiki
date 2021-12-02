Follow these steps carefully to release a new version of the app.

1. Test stuff.
2. Update the version number in [`pubspec.yaml`](pubspec.yaml) and [`lib/config.dart`](lib/config.dart) and commit. The build number does not need to be changed as it will be set by fastlane.
3. Create a draft release (with a new tag).
4. Publish the release. 
5. Wait for the Deploy action of the last commit to finish.
6. Activate the testing account on concrexit: In the production admin, go to user 'appletest', check the 'active' box, and add a membership.
7. Create a new version in [App Store Connect](https://appstoreconnect.apple.com/) with the build from the last TestFlight deployment. Perhaps also create and upload new screenshots. Submit the release for review.
8. Promote the new build in the [Play Store Console](https://play.google.com/console/about/). Perhaps also create and upload new screenshots.
9. When the iOS update has been approved, deactivate the testing account again, and delete its membership.