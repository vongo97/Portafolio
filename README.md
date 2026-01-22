# Eon Tecnologic | Elite AI & Automation Portfolio

Welcome to the official repository of **Eon Tecnologic**, led by **Juan David Valencia Ortiz**. This portfolio showcases advanced AI implementations, autonomous agentes, and premium web design.

## 🚀 Key Features

- **Live AI Interaction:** Integration with **Gemini 2.5 Flash** to provide real-time professional consultation.
- **Autonomous Agents:** Expertise in **n8n** and **Make.com** workflows that reduce human error by 95%.
- **Premium UI/UX:** High-end architectural design with GSAP animations and Tailwind CSS.
- **Full Catalog:** High-conversion samples for SaaS, Cybersecurity, Health, and Luxury brands.

## 🛠️ Tech Stack

- **Core:** HTML5, Tailwind CSS, Vanilla JS.
- **Animations:** GSAP (GreenSock Animation Platform).
- **AI Backend:** Google Gemini API (v1beta).
- **Automation Tools:** n8n, Make.com, Python.

## 🔑 Setup & Configuration

This project is a static web application. To enable the AI chat functionality, you need a Gemini API Key from [Google AI Studio](https://aistudio.google.com/).

1. Clone this repository.
2. Open `index.html`.
3. Locate the `API_KEY` constant in the `<script>` section (line ~470).
4. Replace `"YOUR_API_KEY"` with your actual key.

> **Note:** For production environments, it is recommended to use a backend proxy to protect your API key.

## 🚀 Despliegue en Vercel (Recomendado)

Este proyecto está optimizado para **Vercel**. He incluido una **Serverless Function** (`api/chat.js`) que actúa como un proxy seguro. Esto significa que tu clave API nunca estará expuesta en el navegador del usuario.

### Pasos para desplegar:

1. **Subir a GitHub:** Sube tu proyecto a un repositorio (público o privado).
2. **Conectar con Vercel:** Importa el repositorio desde el dashboard de Vercel.
3. **Configurar Variables de Entorno:**
   - En Vercel, ve a `Settings` > `Environment Variables`.
   - Agrega una nueva variable llamada: `GEMINI_API_KEY`.
   - Pega tu clave real de Google AI Studio como valor.
4. **Desplegar:** ¡Listo! Vercel detectará automáticamente la carpeta `/api` y el chat de IA funcionará de forma segura y profesional.

---
© 2026 Eon Tecnologic - Building the Autonomous Future.
