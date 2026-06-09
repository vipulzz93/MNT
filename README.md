[README.md](https://github.com/user-attachments/files/28747643/README.md)
# Machine History Card System 🏭

A mobile-friendly web application for maintenance management of 5 machines.

---

## 📁 Folder Structure

```
machine-history-app/
│
└── index.html        ← The entire app (single file)
```

That's it! One file = full working app. No installation needed.

---

## 🚀 How to Run on Your Laptop

### Method 1 — Simplest (just open the file)

1. Download `index.html` to your computer
2. Double-click the file
3. It opens in your browser — that's it!

> ⚠️ **Note:** QR codes will work, but when scanning from a phone, the phone
> needs to reach the same URL. For phone access, use Method 2.

---

### Method 2 — Run on Local Network (so your phone can scan QR codes)

You need **Node.js** installed. Download it free from: https://nodejs.org

**Step 1:** Open Command Prompt / Terminal

**Step 2:** Navigate to the folder
```
cd Downloads\machine-history-app
```

**Step 3:** Start a simple server
```
npx serve .
```

**Step 4:** You'll see something like:
```
┌────────────────────────────┐
│  Serving!                  │
│  Local:   http://localhost:3000   │
│  Network: http://192.168.1.5:3000 │
└────────────────────────────┘
```

**Step 5:** 
- Open `http://localhost:3000` on your laptop
- On your phone (same WiFi), open `http://192.168.1.5:3000`
- Now scan the QR codes — they'll open the machine page on your phone!

---

## 📱 Features

### 1. Dashboard
- See all machine statuses at a glance
- Count of Open / In Progress / Completed complaints
- Recent complaints summary

### 2. Machine List
- All 5 machines with emoji icons
- Current status badge
- Open complaint count
- **QR Code button** — tap to see the QR code for that machine

### 3. Machine Detail (tap any machine)
- Full machine info (ID, location, install date)
- Change machine status (Running / Breakdown / Maintenance)
- Report new complaint from here
- Full maintenance history for that machine

### 4. Report Complaint
- Select machine, enter date, describe problem
- Optional photo upload
- Enter your name and submit

### 5. History (All Complaints)
- Filter by Open / In Progress / Completed
- Update status and add action taken remarks

---

## 📦 Pre-loaded Sample Data

| Machine | Sample Complaints |
|---------|------------------|
| Roti Making Machine (MCH-001) | Roller bearing, conveyor belt |
| Boiler (MCH-002) | Pressure gauge, safety valve |
| Cauldron (MCH-003) | Stirrer motor (In Progress) |
| Rice Cleaning Machine (MCH-004) | Sieve mesh (Completed) |
| Fryer Machine (MCH-005) | Heating element (Open) |

---

## 💾 Data Storage

All data is saved in **Local Storage** of your browser.
- Data persists even after closing the tab
- To reset all data: Open browser DevTools → Application → Local Storage → Delete `mhcs_complaints` and `mhcs_status`

---

## 🔗 QR Code Scanning

Each machine has a unique QR code that links to:
```
http://YOUR-IP:3000/index.html?machine=MCH-001
```

When someone scans this code with their phone camera, the app opens directly to that machine's detail page.

---

## 🛠 Technologies Used

| Technology | Purpose |
|-----------|---------|
| React 18 | UI framework |
| Tailwind-style CSS | Styling (custom, inline) |
| QRCode.js | QR code generation |
| Local Storage | Data persistence |
| Babel (browser) | JSX compilation |

No build step. No npm install. No database. Just open and use.

---

## 🔧 How to Modify

### Change machine names/details
Open `index.html`, find the `MACHINES` array near line 20:
```js
const MACHINES = [
  { id: 'MCH-001', name: 'Roti Making Machine', emoji: '🫓', ... },
  ...
]
```
Edit name, emoji, location, installDate, or status directly.

### Add a new machine
Add a new object to the MACHINES array:
```js
{ id: 'MCH-006', name: 'Your Machine Name', emoji: '⚙️', location: 'Room X', installDate: '2024-01-01', status: 'Running' }
```

### Change colors
Find `:root {` near the top of the `<style>` block and edit the CSS variables like `--primary`.

---

## 📞 Support

This app was built as a beginner-friendly single-file application.
Everything is in `index.html` — search for function names to find and edit any feature.
