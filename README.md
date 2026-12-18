# Dhinithya Verma — Java Backend Developer

Personal developer portfolio built with **Java 17**, **Spring Boot**, **Thymeleaf**, and **Bootstrap**, focused on backend engineering, distributed systems, scalable architectures, and modern web applications.

### 🌐 [Explore Live Portfolio →](https://portfolio-ypsb.onrender.com/)

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.5-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-Template%20Engine-005F0F?style=flat-square&logo=thymeleaf&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.2.3-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?style=flat-square&logo=apachemaven&logoColor=white)

---

## About the Portfolio

This repository powers my personal developer portfolio, designed to present my engineering background and work in a clean, cohesive web experience:

- **Technical Skills & Backend Expertise** – Core focus on Java, Spring Boot, microservices, event-driven systems, and cloud technologies.
- **Selected Software Projects** – A curated showcase of backend, full-stack, data, and interactive projects with architecture highlights and source links.
- **Academic Background & Education** – Educational timeline and coursework.
- **Professional Certifications & Achievements** – Verified credentials and technical milestones.
- **Leadership & Extracurriculars** – Leadership roles and community contributions.
- **Resume & Contact** – Downloadable resume and an integrated contact form backed by Spring Mail.

---

## Portfolio Sections

1. **Home** (`/home`) – Introduction, developer profile, core technical focus, and quick navigation.
2. **Projects** (`/projects`) – Featured deep dives and additional projects with technology tags and GitHub links.
3. **Resume** (`/resume`) – Technical arsenal, academic background, certifications, and leadership experience.
4. **Contact** (`/contact`) – Interactive contact form powered by `JavaMailSender` along with professional social links.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Java 17, Spring Boot 3.4.5 (`spring-boot-starter-web`, `spring-boot-starter-mail`), Lombok |
| **Templating** | Thymeleaf (with reusable `menu` and `footer` fragments) |
| **Frontend** | HTML5, CSS3, Bootstrap 5.2.3, Bootstrap Icons 1.8.1, Plus Jakarta Sans |
| **Build & Tooling** | Apache Maven, Maven Wrapper (`mvnw`), Spring Boot DevTools |

---

## Key Features

- **Responsive Design** – Mobile-first layouts built on Bootstrap 5 grid and custom responsive CSS.
- **Consistent Visual Identity** – Unified `#F7F6F4` canvas across all pages with a shared, non-intrusive page-wide abstract background layer.
- **Reusable Thymeleaf Fragments** – Shared navigation (`menu.html`) and footer (`footer.html`) components.
- **Modular Styling** – Global theme rules in `styles.css` paired with page-specific stylesheets (`home.css`, `projects.css`, `resume.css`).
- **Email-Backed Contact Form** – Contact submissions processed via Spring Boot's `JavaMailSender` (`Email_Srv.java`).

---

## Project Structure

```text
portfolio/
├── src/
│   └── main/
│       ├── java/com/professional_info/portfolio/
│       │   ├── PortfolioApplication.java      # Spring Boot entry point
│       │   ├── Email_Srv.java                 # Email service using JavaMailSender
│       │   ├── controller/
│       │   │   └── Homepage.java              # Page & contact form routes
│       │   └── entity/
│       │       └── Contact.java               # Contact form model
│       └── resources/
│           ├── application.yml                # Server port (4412) & mail config
│           ├── static/assets/
│           │   ├── css/
│           │   │   ├── styles.css             # Global theme & shared background
│           │   │   ├── home.css
│           │   │   ├── projects.css
│           │   │   └── resume.css
│           │   ├── js/scripts.js
│           │   ├── images/                    # Profile & project assets
│           │   └── Dhinithya-Resume.pdf
│           └── templates/
│               ├── home.html
│               ├── projects.html
│               ├── resume.html
│               ├── contact.html
│               ├── menu.html                  # Navbar fragment
│               └── footer.html                # Footer fragment
├── mvnw / mvnw.cmd                            # Maven Wrapper
└── pom.xml                                    # Maven dependencies & build config
```

---

## Local Setup & Execution

### Prerequisites

- **Java JDK 17** or higher
- **Maven** (optional — Maven Wrapper is included)

### Clone the Repository

```bash
git clone https://github.com/vDhinithya/portfolio.git
cd portfolio
```

### Run the Application

On Linux / macOS:

```bash
./mvnw spring-boot:run
```

On Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

Once started, open the application in your browser at:

```text
http://localhost:4412
```

> **Note:** The contact form uses SMTP configuration via `SPRING_MAIL_USERNAME` and `SPRING_MAIL_PASSWORD` environment variables defined in `src/main/resources/application.yml`.

---

## Professional Links

- **Live Portfolio:** https://portfolio-ypsb.onrender.com/
- **GitHub:** https://github.com/vDhinithya
- **LinkedIn:** https://www.linkedin.com/in/dhinithya-verma-b72060329/
