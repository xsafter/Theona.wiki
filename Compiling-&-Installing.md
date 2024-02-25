## Downloading app

You can find prebuilt app packages on [Releases page](https://github.com/xsafter/Theona/releases)

## Building app yourself

### Cloning the source & setting up the project
1. Clone the repo
   ```sh
   git clone https://github.com/xsafter/Theona.git
   ```
2. Open the project with Android Studio and Sync it


### Getting required API keys

- Mapbox API key

Theona uses Mapbox as main maps provider, so the app can't be compiled without Mapbox. To get all the essential things you need to:
1. Register account at [mapbox.com](https://account.mapbox.com/auth/signup/)
2. Get the free API key on the [dedicated page](https://account.mapbox.com/access-tokens/)
3. Set the key in your local `gradle.properties` (Linux/MacOS: `~/.gradle/gradle.properties`):
```properties
MAPBOX_DOWNLOADS_TOKEN=YOUR_SECRET_MAPBOX_ACCESS_TOKEN
```

- _Optional_: Sentry API key.

The app uses [Sentry](https://sentry.io) as crash analytics provider, so if you want to reproduce the build with it you need to set up Sentry in your project like this:
1. Register your account and setup project at [https://sentry.io/](https://sentry.io/signup/)
2. Create an API token and add it to `sentry.properties` in the Project's root or to Sentry CLI RC (as I do):
Linux/MacOS: `~/.sentryclirc`
```toml
[auth]
token=your_token_here
```

**Important**: If you don't want to use Sentry to build app, delete the following lines in your `app/build.gradle.kts`:
```kts
plugins {
    //...
    id("io.sentry.android.gradle") version "3.12.0"
    //...
}
//...
sentry {
    includeSourceContext.set(true)
}
   ```
### Building the app
Now, you're ready to build the app!
Build & run the debug version app:
```sh 
./gradlew assembleDebug
```
Build & run the release version app (it'll take longer to compile):
```sh 
./gradlew assembleRelease
```
The release APKs are in project's `app/release/`

### Known build problems