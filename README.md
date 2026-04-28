Cloud Computing Mini Project — AWS S3 + CloudFront Deployment
📌 Project Title:

Static Website Hosting on Amazon S3 with CloudFront CDN

🌐 Live Project URL

Your deployed website is available at:
👉 https://d1dthe757gxg1z.cloudfront.net

📖 Project Overview

This project demonstrates how to host a static website using Amazon S3 and deliver it globally using Amazon CloudFront.
The project highlights cloud concepts like:

Static website hosting
Content Delivery Network (CDN)
Global edge caching
Scalability & high availability
HTTPS-enabled delivery
🏗️ Technologies Used
AWS S3 – Static website hosting
AWS CloudFront – Global CDN
HTML / CSS / JavaScript – Frontend
AWS Console – Configuration & deployment
📁 Project Structure
/project
│── index.html
│── style.css
│── script.js
│── README.md
⚙️ Steps Performed
1️⃣ Create S3 Bucket
Open AWS Console → S3
Click Create Bucket
Assign unique bucket name
Region: ap-south-1 (Mumbai)
Uncheck “Block all public access”
Upload website files (index.html, style.css, script.js)
2️⃣ Enable Static Website Hosting in S3
Go to Bucket → Properties
Scroll to Static Website Hosting
Enable it

Set:

Index Document: index.html
Copy the S3 Website Endpoint
3️⃣ Set S3 Bucket Policy (Public Access)

Add this policy (replace bucket name if needed):

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::utsav-cloud-project-123/*"
    }
  ]
}
4️⃣ Create CloudFront Distribution
Open AWS → CloudFront
Click Create CloudFront Distribution
Distribution type: Single website or app
Origin: Select S3 Website Endpoint

Set:

Default Root Object: index.html
Viewer Protocol Policy: Redirect HTTP → HTTPS
Security (WAF): Do Not Enable
Click Create Distribution

Wait 2–5 minutes.

🌍 Final CloudFront URL

Your global CDN link:
👉 https://d1dthe757gxg1z.cloudfront.net

🎯 Features of the Project
Fully hosted static website
Delivered through CloudFront CDN
HTTPS enabled automatically
Fast load time using global edge locations
Zero server maintenance
Professional cloud deployment architecture
📚 Learning Outcomes

By completing this project, you learned:

How to use AWS S3 for hosting
Configuring bucket permissions
Setting up CloudFront distribution
Linking S3 → CloudFront
Implementing a real cloud deployment workflow
🏁 Conclusion

This mini project successfully demonstrates cloud computing fundamentals using AWS S3 and CloudFront.
It is fully functional, globally accessible, and follows modern cloud architecture practices.