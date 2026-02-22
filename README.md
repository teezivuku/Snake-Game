# 🐍 Snake Game (Python)

A classic Snake game built using Python and the Turtle graphics module, structured using Object-Oriented Programming principles.

This project focuses on clean architecture, game logic handling, and state management — including persistent high score tracking.

---

## 🎮 Game Overview

The player controls a snake that grows in length each time it consumes food.

The game ends when:
- The snake collides with the wall
- The snake collides with itself

A persistent high score system tracks the best score across sessions.

---

## 🧠 Concepts Applied

This project demonstrates:

- Object-Oriented Programming (OOP)
- Multi-file project structure
- Dynamic object growth using lists
- Collision detection logic
- Game loop architecture
- Persistent state management (high score saving)
- Clean Git workflow and version control

---

## 🏗 Project Structure

```
SnakeGame/
│
├── main.py
├── snake.py
├── food.py
├── scoreboard.py
├── highscore.txt
└── README.md
```

### Module Responsibilities

- `snake.py` → Snake body creation, movement logic, growth handling  
- `food.py` → Random food spawning  
- `scoreboard.py` → Score tracking & persistent high score  
- `main.py` → Game loop coordination and collision handling  

---

## 🚀 Features

- Smooth snake movement
- Growing body mechanics
- Wall collision detection
- Self-collision detection
- Persistent high score saved to file
- Clean separation of concerns

---

## ▶️ How to Run

1. Ensure Python 3 is installed.
2. Clone this repository:

```bash
git clone <your-repo-link>
```

3. Navigate into the folder:

```bash
cd SnakeGame
```

4. Run:

```bash
python main.py
```

---

## 📸 Demo



```
![Snake Game Demo](images/demo.png)
```

---

## 📈 Development Notes

This project was originally built earlier in my learning journey and later refactored to include:

- Persistent high score functionality
- Improved project structure
- Cleaner class separation

It represents continued refinement of foundational game development and object-oriented design skills.