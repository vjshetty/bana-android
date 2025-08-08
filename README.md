# BANA Android App

A modern Android app for the Bunts Association of North America (BANA) built with Jetpack Compose, Material3, and following Android best practices.

## 🚀 Features

### 🏠 Landing Page
- Renders the main BANA website (https://www.bana.org) as the app's landing page
- Full WebView integration with native Android navigation
- Pull-to-refresh functionality and comprehensive error handling

### 🍔 Navigation Drawer  
- Material3 navigation drawer with smooth animations
- Clean, modern UI following Material Design guidelines
- Menu sections: Home, Spotlight (Blog), Resources, About BANA, Settings

### 📰 Spotlight Section
- Direct access to BANA's blog section (https://www.bana.org/blog)
- Community stories, interviews, and updates

### 📚 Resources Section
- Access to BANA's resources page (https://www.bana.org/resources)
- BANA Knowledge Hub, Business Directory, BuntRoots, and more

### 🆕 Enhanced Native Features
- **Material3 Design**: Modern Android UI components
- **Dark Theme Support**: Automatic dark/light theme switching
- **Loading States**: Visual feedback during page loads
- **Error Handling**: Graceful error messages with retry options
- **Share Functionality**: Share pages via native Android share sheet
- **WebView Enhancements**: Back/forward gestures, zoom controls

## 🛠 Technical Implementation

### Architecture
- **Jetpack Compose**: Modern declarative UI framework
- **Material3**: Latest Material Design components
- **Hilt**: Dependency injection for clean architecture
- **MVVM**: Model-View-ViewModel architecture pattern

### Key Components
- `MainActivity`: Main app entry point with Compose integration
- `BanaApp`: Main composable with navigation and state management
- `BanaWebView`: WebView wrapper with loading states and error handling
- `BanaNavigationDrawer`: Material3 navigation drawer component
- `BanaApplication`: Application class with Hilt configuration

## 📱 Requirements

- **Minimum SDK**: API 24 (Android 7.0)
- **Target SDK**: API 34 (Android 14)
- **Kotlin**: 1.9.22+
- **Android Studio**: Arctic Fox or later
- **Gradle**: 8.2.2+

## 🚀 Setup Instructions

### Build and Run
1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/bana-android.git
   cd bana-android
   ```

2. **Open in Android Studio**:
   - Open Android Studio
   - Select "Open an existing Android Studio project"
   - Navigate to the `bana-android` folder and select it

3. **Sync and Build**:
   - Wait for Gradle sync to complete
   - Connect an Android device or start an emulator
   - Click the "Run" button or press `Shift + F10`

## 📦 Dependencies

### Core Android
- `androidx.core:core-ktx:1.12.0`
- `androidx.appcompat:appcompat:1.6.1`
- `com.google.android.material:material:1.11.0`

### Jetpack Compose
- `androidx.compose:compose-bom:2024.01.00`
- `androidx.compose.material3:material3`
- `androidx.activity:activity-compose:1.8.2`

### Dependency Injection
- `com.google.dagger:hilt-android:2.48`

### WebView
- `androidx.webkit:webkit:1.8.0`

## 📱 Google Play Store Ready

This app is designed with Google Play Store submission in mind:
- **Native Android Features**: Material3 design, proper navigation
- **Error Handling**: Comprehensive error states and user feedback
- **Accessibility**: Content descriptions and accessibility features
- **Performance**: Optimized WebView loading and caching

## 🌐 About BANA

BANA (Bunts Association of North America) serves the Bunts community in North America with:
- Community news and updates
- Cultural resources and information
- Business networking opportunities
- Educational content and scholarships
- Regional events and celebrations

---

*Created by Vijeth Shetty*
*Version 1.0 - Enhanced for Google Play Store submission*
