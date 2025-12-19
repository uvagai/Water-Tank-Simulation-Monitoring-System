# Water-Tank-Simulation-Monitoring-System
A Python + Streamlit based Water Tank Simulation project that models water inflow and outflow over time, tracks the current water level, and provides alerts for overflow and low-water conditions.

This project demonstrates problem-solving skills, real-world logic, and UI development.

🚀 Project Overview

Water tanks are commonly used in residential and industrial systems.
This project simulates how a water tank behaves based on:

Tank capacity

Inflow rate (water coming in)

Outflow rate (water being used)

Time duration

The system dynamically updates the water level and alerts the user when:

 The tank is about to overflow

 The water level is critically low

** Key Features**

 Real-time water level simulation

 Time-based inflow and outflow calculation

 Overflow alert system

 Low water level warning

 Simple and interactive Streamlit UI

Clean Python logic (easy to explain in interviews)

**🛠️ Tech Stack**

Python

Streamlit

Basic Math & Simulation Logic

(No external APIs, no paid services)

**📁 Project Structure**

water_tank_project/

│
├── app.py        # Streamlit application (logic + UI)

├── README.md     # Project documentation

└── requirements.txt


**⚙️ How It Works (Logic)**

**User enters:**

Tank capacity

Initial water level

Inflow rate

Outflow rate

Simulation time

**System calculates water level at each time step

Alerts are triggered if:**

Water exceeds tank capacity (overflow)

Water falls below minimum threshold

**▶️ How to Run the Project**

1️⃣ Install dependencies
pip install streamlit


**2️⃣ Run the app**
streamlit run app.py


The app will open automatically in your browser.

**📌 Example Use Cases**

Smart home water monitoring

Understanding tank capacity planning

Learning simulation-based problem solving

Python + Streamlit practice project
