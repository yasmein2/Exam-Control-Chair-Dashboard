# Exam-Control-Chair-Dashboard
# 📋 AI Exam Control & Incident Reporting Dashboard

An administrative dashboard designed for school and university exam committees to track student attendance, proctoring logs, and automatically draft formal administrative incident reports using **Python**, **Pandas**, **Gradio**, and **Google Gemini API**.

## 🚀 Key Features
- **Real-Time Attendance & Incident Logging:** Timestamped digital tracking of absences, late arrivals, and exam rule violations displayed in a live `Pandas` dataframe.
- **Automated Formal Report Generation:** Uses conditional logic to trigger `Gemini API` for critical incidents (e.g., exam violations or medical emergencies), converting brief proctor notes into structured, print-ready formal reports.
- **User-Friendly Interface:** Built with `Gradio` for rapid deployment and intuitive use by exam supervisors.

## 🛠️ Tech Stack
- **Language & Data:** `Python 3`, `Pandas`
- **Generative AI:** `google-genai` (`gemini-2.5-flash`)
- **Frontend UI:** `Gradio`
