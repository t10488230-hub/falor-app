## Falor Messenger Capacitor Build Plan

### Overview
Replacing the default Capacitor web interface with the Falor messenger code, configuring Android safe-area margins, and building a release APK.

### Stage 1: Code Integration (Tasks 1)
- **Objective**: Replace the standard Vite template interface with the Falor messenger HTML/CSS/JS while preserving all Supabase logic and design.
- **Actions**:
  1. Locate and read the Falor messenger code files
  2. Integrate the design into `index.html` and `src/` files
  3. Ensure Supabase initialization and all JS logic remain functional
  4. Make the interface responsive for mobile screens

### Stage 2: Android Safe-Area Configuration (Task 2)
- **Objective**: Configure `capacitor.config.json` and `src/index.html`/meta tags to prevent interface elements from being hidden behind Android status bar and navigation bar.
- **Actions**:
  1. Add `<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">` to `index.html`
  2. Configure `capacitor.config.json` with appropriate settings
  3. Potentially add `android:windowSoftInputMode` and status bar styling in the native Android config
  4. Test that content respects safe-area insets

### Stage 3: Capacitor Sync and APK Build (Task 3)
- **Objective**: Synchronize web assets with Android and build a release APK.
- **Actions**:
  1. `npm run build` to generate optimized assets in `dist/`
  2. `npx cap sync android` to copy web assets into the Android project
  3. Build release APK using Android Gradle (this runs in GitHub Actions CI normally; in this sandbox we'll attempt the build steps)

### Expected Outcomes
- Updated `index.html` with Falor messenger design
- Updated `src/main.js` and `src/style.css` with messenger interface
- Capacitor config with safe-area considerations
- Built `android/app/release.apk` file ready for installation