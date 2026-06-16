# 🎥 YT Connector

YT Connector is a secure video management platform that enables YouTube creators to collaborate with editors without sharing their YouTube credentials. The platform uses OAuth authentication to allow editors to upload videos directly to a creator's YouTube channel.

## 🚀 Features

- 🔐 Secure User Authentication
- 👥 Role-Based Access (Creator & Editor)
- 🔗 Connect YouTube Account using Google OAuth
- 📤 Upload Videos to YouTube Channel
- 📊 Dashboard for Managing Uploads
- 📝 Video Metadata Management (Title, Description, Tags)
- 📂 File Upload and Storage Management
- 🎨 Responsive User Interface
- 🐳 Docker Support

---

## 🛠️ Tech Stack

### Frontend
- HTML
- CSS
- JavaScript
- Bootstrap

### Backend
- Python
- Flask
- SQLite

### APIs & Authentication
- YouTube Data API v3
- Google OAuth 2.0

### Deployment & Tools
- Docker
- Git & GitHub

---

## 📁 Project Structure

```bash
YT-connector/
│
├── app/
│   ├── auth/
│   ├── dashboard/
│   ├── uploads/
│   └── templates/
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── instance/
│   └── database.db
│
├── requirements.txt
├── Dockerfile
├── run.py
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/tejas2004-tk/YT-connector.git
cd YT-connector
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

#### Windows
```bash
venv\Scripts\activate
```

#### Linux/Mac
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file:

```env
SECRET_KEY=your_secret_key
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
YOUTUBE_API_KEY=your_youtube_api_key
```

### 5. Run the Application

```bash
python run.py
```

Open:

```
http://127.0.0.1:5000
```

---

## 🔄 Workflow

1. User registers and logs in.
2. Creator connects their YouTube account using Google OAuth.
3. Creator assigns editor permissions.
4. Editor uploads video through the platform.
5. Video gets published directly to the creator's YouTube channel.

---

## 📸 Screenshots

Add screenshots here:

- Login Page
- Dashboard
- YouTube Connection Page
- Upload Page

---

## 🔐 Security Features

- OAuth 2.0 Authentication
- No sharing of YouTube passwords
- Secure session management
- Role-based access control

---

## 🎯 Future Enhancements

- Video scheduling
- Analytics dashboard
- Multi-channel support
- Email notifications
- Team management system
- Video approval workflow

---

## 🤝 Contributing

1. Fork the repository.
2. Create a new branch.

```bash
git checkout -b feature-name
```

3. Commit changes.

```bash
git commit -m "Added new feature"
```

4. Push the branch.

```bash
git push origin feature-name
```

5. Create a Pull Request.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Developer

**Tejas Sandeep Kole**

- GitHub: https://github.com/tejas2004-tk
- Project: YT Connector

⭐ If you like this project, give it a star on GitHub!
