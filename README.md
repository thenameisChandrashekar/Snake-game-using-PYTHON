# Snake Game using Python

The classic Snake game, built with Pygame. Eat apples, grow longer and don't crash.

![Gameplay](docs/gameplay.png)

## Features

- Start menu, instructions, pause and game-over screens
- Score that goes up with each apple
- Snake head and tail images that turn with the direction
- Play again without restarting the program

## Controls

| Input | Action |
|---|---|
| Arrow keys | Change direction |
| Click the pause button | Pause or resume |
| P, or click Play Game | Start from the menu |
| Q | Quit from the menu |

## Design

```mermaid
flowchart LR
    A[Read keys] --> B[Move the head<br/>10 pixels]
    B --> C{Hit an edge<br/>or itself?}
    C -->|Yes| D[Game over]
    C -->|No| E{On an apple?}
    E -->|Yes| F[Grow, add 1 to score,<br/>place a new apple]
    E -->|No| G[Draw]
    F --> G
    G --> A
```

- The snake is a list of positions. Each step adds a new head and removes the tail, unless it has just eaten.
- The game runs at 15 frames a second.
- Turning straight back is blocked, so the snake can't reverse into itself.

## Tech stack

Python, Pygame

## Run it

```bash
pip install pygame
python code.py
```

Run it from this folder, because the game loads its images from here.
