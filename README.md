# CRC Mobile App

CRC Mobile App is a Flutter-based mobile application for remotely controlling and monitoring a car.  
The app provides secure access, real-time car status, remote control buttons, climate control, language selection, theme mode, and profile settings.

---

## 📌 Project Description

CRC Mobile App allows users to control car functions remotely through a mobile application.  
Users can lock or unlock the car, control alarms, manage A/C temperature, view battery and speed status, and check the car location on the map.

The project was developed using Flutter and follows a modern mobile app structure with BLoC state management, API integration, real-time communication, and local data storage.

---

## ⚙️ Main Functionalities

### 🔐 Authentication and Security

- Create a 4-digit PIN code
- Confirm PIN code
- Verify PIN code before accessing the app
- Change PIN code
- Change password
- Securely store user access data
- Protect app access using PIN verification

### 🚗 Remote Car Control

- Lock and unlock the car remotely
- Turn car power on/off
- Control alarm system
- Open trunk control
- Steering / car control button
- Remote action buttons for vehicle features
- Send commands to the car through the mobile app

### ❄️ A/C Control

- Open A/C control screen
- Turn A/C on and off
- Switch between cold and warm modes
- Increase and decrease temperature
- Display current A/C temperature
- Show selected climate mode visually

### 📊 Car Status Monitoring

- Display selected car model
- Show car speed
- Show battery percentage
- Display car image
- Monitor vehicle status from the dashboard
- Show available remote control options

### 🌍 Localization

- Uzbek language
- English language
- Russian language
- Change app language from profile screen
- Localized UI texts

### 🎨 Theme Mode

- Light mode
- Dark mode
- System mode
- Theme selection from profile screen
- Adaptive UI for different modes

### 🗺 Map

- Display car location on map
- Show vehicle position using Yandex Map
- Provide location-based monitoring

---

## 🛠 Technologies Used

- Flutter
- Dart
- BLoC
- Dio
- Retrofit
- WebSocket
- Hive
- Secure Storage
- REST API
- Yandex Map
- Localization
- Light / Dark Theme

---

## 📱 Screenshots

### Light Mode

| PIN Code Creation | PIN Code Confirmation | Home Dashboard |
|---|---|---|
| <img width="250" src="https://github.com/user-attachments/assets/61713f4d-a32e-4bc2-81ed-389fd0217345" /> | <img width="250" src="https://github.com/user-attachments/assets/26195abb-cf47-41f9-bbdc-8a4e3a2d1001" /> | <img width="250" src="https://github.com/user-attachments/assets/e1be6f85-c6d6-4a24-88fb-b4544e4c40f9" /> |

| A/C Control | Profile Settings | Language Selection |
|---|---|---|
| <img width="250" src="https://github.com/user-attachments/assets/e7ef42c2-15ca-4072-b7ca-04d6abc7b9fd" /> | <img width="250" src="https://github.com/user-attachments/assets/0df3537f-ce42-4c4f-96fa-f5c6983c7402" /> | <img width="250" src="https://github.com/user-attachments/assets/5674fa35-990c-4dfb-86aa-ec4066347cf5" /> |

| Theme Selection | Password Change | Map View |
|---|---|---|
| <img width="250" src="https://github.com/user-attachments/assets/4bc44560-88e0-4286-a8f2-b869ecfc0368" /> | <img width="250" src="https://github.com/user-attachments/assets/a621761d-a256-4e88-a9cd-6b30383ea642" /> | <img width="250" src="https://github.com/user-attachments/assets/16102483-c5a5-4ddb-bbf9-828d17edcfc5" /> |

---

### Dark Mode

| Dark Home Dashboard | Dark A/C Control |
|---|---|
| <img width="250" src="https://github.com/user-attachments/assets/b89ec12b-04e1-48af-9b8d-0832c0391253" /> | <img width="250" src="https://github.com/user-attachments/assets/5b9ad39c-ee1b-40b9-ad00-425b13c27972" /> |

---

## 👩‍💻 My Role

I worked on the mobile development part of the project.

My responsibilities included:

- Building app screens using Flutter
- Creating PIN code screens
- Implementing PIN confirmation and verification flow
- Implementing password change UI
- Developing car dashboard UI
- Building A/C control screen
- Adding profile settings screen
- Implementing language selection
- Implementing light and dark theme support
- Integrating REST APIs using Dio and Retrofit
- Working with WebSocket for real-time updates
- Using Hive and Secure Storage for local data
- Handling loading, success, and error states with BLoC
- Creating responsive and clean UI components
- Connecting UI actions with business logic

---

## 🔄 State Management

The project uses BLoC for state management.  
BLoC helps separate UI from business logic and makes the app easier to maintain.

BLoC was used for:

- PIN creation flow
- PIN confirmation flow
- Password change states
- Car control actions
- A/C control states
- Loading, success, and error handling
- API response management

---

## 🌐 API Integration

The app communicates with backend services using REST API and WebSocket.

### REST API

REST API integration was implemented using Dio and Retrofit.

Used for:

- Authentication
- User data
- Car information
- Password change
- Remote control actions

### WebSocket

WebSocket was used for real-time communication and status updates.

Used for:

- Real-time car status
- Live updates from the vehicle
- Instant response for remote actions

---

## 💾 Local Storage

The app uses local storage to save important user data securely.

Used technologies:

- Hive
- Secure Storage

Used for:

- Saving user access data
- Storing PIN-related information
- Keeping app settings
- Saving selected language
- Saving selected theme mode

---

## 🎨 UI/UX

The application has a clean and modern interface designed for easy car control.

UI features include:

- Simple PIN input screens
- Modern dashboard layout
- Car image preview
- Circular A/C temperature controller
- Profile and settings screens
- Light and dark mode support
- User-friendly action buttons
- Clean spacing and readable typography

---

## 📌 Project Type

This repository is created as a public case study for portfolio purposes.  
The original project source code is private and cannot be shared publicly because of confidentiality reasons.

---

## 🔒 Note

This is a case-study repository.  
The original source code is private due to confidentiality reasons.

A demo or code walkthrough can be provided during the interview upon request.
