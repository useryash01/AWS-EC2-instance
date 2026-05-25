# AWS-EC2-Instance — File Upload App

A simple Node.js file upload application built with Express and Multer, deployed on AWS EC2.

## Features

- Upload images and PDF files via a web interface
- Supports JPEG, JPG, PNG, GIF, and PDF formats
- File size limit of 1MB
- Files stored locally in the `uploads/` directory
- Dockerized for easy deployment
- Deployed with Nginx as a reverse proxy and PM2 for process management

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js v4.22.2
- **File Upload**: Multer v1.4.5
- **Web Server**: Nginx (Reverse Proxy)
- **Process Manager**: PM2
- **Containerization**: Docker
- **Cloud**: AWS EC2

## Project Structure

```
AWS-EC2-instance/
├── index.js          # Main application file
├── index.html        # Frontend upload form
├── Dockerfile        # Docker configuration
├── package.json      # Project dependencies
└── uploads/          # Uploaded files stored here
```

## Getting Started

### Prerequisites

- Node.js v18+
- npm

### Installation

1. Clone the repository:
```bash
git clone https://github.com/useryash01/AWS-EC2-instance.git
cd AWS-EC2-instance
```

2. Install dependencies:
```bash
npm install
```

3. Start the server:
```bash
node index.js
```

4. Open your browser and visit:
```
http://localhost:3000
```

## Running with Docker

1. Build the Docker image:
```bash
docker build -t file-upload-app .
```

2. Run the container:
```bash
docker run -p 3000:3000 file-upload-app
```

3. Open your browser and visit:
```
http://localhost:3000
```

## Deployment on AWS EC2

### 1. SSH into EC2
```bash
ssh -i "your-key.pem" ec2-user@your-ec2-ip
```

### 2. Install Node.js
```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

### 3. Install Dependencies & Start App
```bash
npm install
node index.js &
```

### 4. Set Up Nginx Reverse Proxy
```bash
sudo apt install nginx -y
sudo nano /etc/nginx/sites-available/myapp
```

Add this config:
```nginx
server {
    listen 80;
    server_name your-ec2-public-ip;
    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Enable and restart Nginx:
```bash
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo systemctl restart nginx
```

### 5. Keep App Running with PM2
```bash
sudo npm install -g pm2
pm2 start index.js
pm2 startup
pm2 save
```

## Usage

1. Open the app in your browser
2. Click **Choose File** and select an image or PDF (max 1MB)
3. Click **Upload**
4. File will be saved in the `uploads/` folder

## Allowed File Types

| Type | Extensions |
|------|------------|
| Images | `.jpeg`, `.jpg`, `.png`, `.gif` |
| Documents | `.pdf` |

## Dependencies

| Package | Version |
|---------|---------|
| express | ^4.22.2 |
| multer | ^1.4.5-lts.1 |

## Notes

- Maximum file size is **1MB**
- Only image and PDF files are accepted
- Make sure port **80** and **3000** are open in your AWS Security Group

## License

ISC
