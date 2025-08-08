# Secrets Project

A simple Node.js + Express application that asks the user for a password before granting access to a secret page.

## 📌 Project Overview
When the application starts, it serves an `index.html` page where the user is prompted to enter a password.  
- If the correct password (`ILoveProgramming`) is entered, the server responds with `secret.html`.
- If the password is incorrect, the user stays on `index.html`.

This project demonstrates basic request handling, routing, and serving static files with **Express**.

---

## 📂 Folder Structure
```
Secrets Project/
│
├── node_modules/          # Node.js dependencies
├── public/                # Public folder containing HTML files
│   ├── index.html
│   └── secret.html
├── index.js               # Main server file
├── package.json           # Project metadata and dependencies
├── package-lock.json      # Dependency lock file
```

---

## ⚙️ Installation

1. **Clone the repository**  
   ```bash
   git clone <repository_url>
   cd secrets-project
   ```

2. **Install dependencies**  
   ```bash
   npm install
   ```

---

## ▶️ Usage

1. **Start the server**  
   ```bash
   node index.js
   ```
   (or if you have nodemon installed)  
   ```bash
   nodemon index.js
   ```

2. **Open your browser** and go to:  
   ```
   http://localhost:3000
   ```

3. **Enter the password**:  
   ```
   ILoveProgramming
   ```
   - Correct password → You’ll see the `secret.html` page.
   - Incorrect password → You’ll remain on the `index.html` page.

---

## 🛠 Technologies Used
- **Node.js**
- **Express.js**
- **HTML5**

---

## 📜 License
This project is for learning purposes and does not carry any specific license.

---
