
# 📚 Library Management System (C++)

A simple console-based library management program implemented in a single source file (`1.cpp` / `main.cpp`). Use this README to build, run, and interact with the app.

---

## 🛠️ Build (Windows)

-- Using MinGW / g++ (recommended):

```bash
g++ -std=c++17 "main.cpp" -o main.exe
```

-- Using Visual Studio (MSVC) via Developer Command Prompt:

```bash
cl /EHsc "main.cpp"
```

> Run these commands from the project folder (where `main.cpp` lives).

---

## ▶️ Run

```bash
.\main.exe
```

Press the displayed keys as prompted to navigate the menus.

---

## 🔑 Default credentials

- Username: **admin**
- Password: **pass**

Enter these at the initial login prompt.

---

## 📁 Files used by the program

- `library.txt` — book records
- `member1.txt` — student members
- `member2.txt` — faculty members
- `temp.txt` — temporary file used for edits

All files are read/written in the project folder. The app appends/creates them if missing.

---

## 📝 How to interact (quick guide)

- After login you'll see the main menu. Enter `1`..`8` to choose an action, or `E` / `e` to exit.
- Input details (most prompts use `cin >>`, so prefer single-word names):
	- Add Book (`1`): Book name, date (`dd/mm/yy`), status (`A`/`O`), price (number).
	- Search Book (`2`): choose `1` (name), `2` (availability), or `3` (ID) then provide the value.
	- Update Book Status (`3`): provide Book ID (integer).
	- Add Member (`4`): choose `1` Student or `2` Faculty, then provide name and number of books issued.
	- Verify Member (`5`), Issue Book (`6`), Return Book (`7`): follow prompts for student/faculty, member name/ID and Book ID.
	- Member Registration (`8`): enter name and password (saved to `member1.txt` or `member2.txt`).

---

## ⚠️ Important notes & troubleshooting

- Inputs use `cin >>` — multi-word names will be split. To accept full names, replace `cin >>` with `std::getline()` in code.
- If `g++` or `cl` is not found, install MinGW-w64 or Visual Studio and open a terminal with proper PATH (or use the Developer Command Prompt).
- If files won't open or write, check your current working directory and file permissions.

---

## ✨ Suggested improvements

- Use `std::string` instead of raw `char*` arrays to simplify string handling and avoid buffer issues.
- Replace `cin >>` with `std::getline()` for inputs that may include spaces (names, book titles).
- Add input validation and error handling for file I/O and numeric parsing.

---
