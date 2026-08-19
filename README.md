# 🎟️ VIP Event Guest Book — Week 5 Assignment

A responsive event management web application that dynamically updates an in-memory guest list, tracks attendee statistics, and renders output instantly using JavaScript DOM manipulation.

🌐 Live Demo: https://mellow-tiramisu-1d01d4.netlify.app/
🔗 Repository: https://github.com/wdnmaster/guest-book

---

## 🚀 Features

* Dynamic List Rendering: Generates structured HTML list elements on the fly based on user input.
* Data Sanitization: Trims surrounding whitespace and prevents blank submissions.
* Real-Time Stats Counter: Automatically calculates and updates the total attendee count badge.
* Interactive UI: Built with custom CSS styles, styled form controls, and subtle hover interactions.

---

## 🛠️ Code Architecture

The core component relies on an array-driven builder function to construct DOM structures cleanly:

function generateListHTML(listData) 
    if (!listData || listData.length === 0) 
        return "";
    
    
    let htmlString = "";
    listData.forEach(name => 
        htmlString += `<li>${name}</li>`;
    );
    
    return htmlString;


---

## 🧰 Tech Stack

* HTML5: Form elements, structural containers, and list markup.
* CSS3: Flexible layout (Flexbox), custom badge design, and interface controls.
* JavaScript (ES6+): Array state management, event handling, string trimming, and dynamic DOM injection.
* Hosting / Deployment: Netlify.

---

## 📦 Getting Started

1. Clone the repository:
   git clone https://github.com/wdnmaster/guest-book.git
   cd guest-book

2. Run locally:
   Open index.html directly in any web browser or launch using VS Code Live Server.

---

## 📄 License

Distributed under the MIT License.
