A Java-based console application that simulates core banking operations — built with clean Object-Oriented Programming principles using Java SE 18 and Eclipse IDE.


📋 Table of Contents


About the Project
Features
Tech Stack
Getting Started
Project Structure
OOP Concepts Used
Author



📌 About the Project

The Banking Management System is a command-line Java application designed to simulate real-world banking operations. It allows users to create accounts, perform transactions, and manage their finances through a simple menu-driven interface. This project demonstrates the practical implementation of core Java and OOP concepts in a real-world scenario.


✨ Features


🆕 Create Bank Account — Register new customers with account details
💰 Deposit Money — Add funds to an existing account
💸 Withdraw Money — Withdraw funds with balance validation
📊 Check Balance — View current account balance
🔄 Fund Transfer — Transfer money between accounts
📋 View Account Details — Display complete customer information
❌ Delete Account — Remove an account from the system
📜 Transaction History — Track all deposits and withdrawals



🛠 Tech Stack

TechnologyDetailsLanguageJava SE 18IDEEclipse IDEParadigmObject-Oriented Programming (OOP)InterfaceConsole / Command-Line


🚀 Getting Started

Prerequisites


Java SE 18 or above installed — Download JDK
Eclipse IDE (optional, can also run via terminal)


Run with Eclipse IDE


Clone the repository


bash   git clone https://github.com/your-username/BankingManagementSystem.git


Open Eclipse IDE

Go to File → Open Projects from File System
Select the cloned project folder
Click Finish



Run the project

Right-click the main file inside src/
Select Run As → Java Application





Run via Terminal

bash# Navigate to the project directory
cd BankingManagementSystem

# Compile the source files
javac -d bin src/*.java

# Run the application
java -cp bin Main


Note: Replace Main with your actual main class name if different.




📁 Project Structure

BankingManagementSystem/
│
├── src/                    # Java source files
│   ├── Main.java           # Entry point — main menu
│   ├── BankAccount.java    # Account model (attributes & methods)
│   ├── Bank.java           # Core banking operations
│   └── ...                 # Additional classes
│
├── bin/                    # Compiled .class files (auto-generated)
│
├── .classpath              # Eclipse classpath configuration
├── .project                # Eclipse project metadata
└── README.md               # Project documentation


🧩 OOP Concepts Used

ConceptApplicationEncapsulationPrivate fields with getter/setter methods in account classesInheritanceExtending base account types (e.g., Savings, Current)AbstractionAbstract classes / interfaces for banking operationsPolymorphismMethod overriding for different account behaviors
