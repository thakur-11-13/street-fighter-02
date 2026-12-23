# Street Fighter II Recreation (C++ / SFML)

<p align="center">
  <b>A 2D fighting game coded from scratch in C++ with the SFML graphics library. No game engine.</b>
</p>

<p align="center">
  <a href="https://drive.google.com/file/d/1vPtcj7CI7zcAfuPUd1NIYvbD8SOHr29r/view?usp=sharing">
    <img src="https://img.shields.io/badge/%E2%96%B6%20%20WATCH%20THE%20GAMEPLAY%20PREVIEW-E50914?style=for-the-badge&logo=googledrive&logoColor=white" alt="Watch the gameplay preview" height="48">
  </a>
</p>

<p align="center">
  <i>Running the project requires a local SFML setup, so the preview video shows the game in action.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/SFML-8CC445?style=flat-square" alt="SFML">
  <img src="https://img.shields.io/badge/Visual%20Studio%202022-5C2D91?style=flat-square&logo=visualstudio&logoColor=white" alt="Visual Studio 2022">
</p>

---

## Table of Contents

- [Overview](#overview)
- [Project at a Glance](#project-at-a-glance)
- [Features](#features)
- [Architecture and Design Decisions](#architecture-and-design-decisions)
- [Engineering Challenges](#engineering-challenges)
- [Tech Stack](#tech-stack)
- [Future Plans](#future-plans)
- [Disclaimer](#disclaimer)

---

## Overview

This project recreates the arcade classic *Street Fighter II* **from scratch**. Every gameplay system, including the game loop, input handling, animation, collision, combat, health and audio triggers, is manually coded in C++ on top of SFML, without Unity, Unreal or any other game engine.

The current build is a complete **player vs player** fight between **Chun-Li** and **Ryu**, from the first hit to the death and victory animations.

## Project at a Glance

| | |
|---|---|
| **Language** | C++ |
| **Library** | SFML (no game engine) |
| **Codebase** | 36 functions, 3200+ lines of code |
| **Development history** | 172 commits, May to December 2026 |
| **Game mode** | Player vs Player |
| **Playable characters** | Chun-Li and Ryu |
| **Animations** | 23 animations for each character, making it 46 animations |

---

## Features

### Movement and Defence

- Idle, walk forward and walk backward
- Neutral jump, forward jump and backward jump
- Sit (crouch)
- Standing block and sitting block

### Attacks

| Type | Light | Medium | Heavy | Crouching |
|---|:---:|:---:|:---:|:---:|
| **Punch** | ✅ | ✅ | ✅ | ✅ |
| **Kick** | ✅ | ✅ | ✅ | ✅ |

### Combat and Damage

- Hitbox-based hit detection between characters
- Separate hurt animations for being hit while standing, sitting, standing and blocking, and sitting and blocking
- A different damage value for each of those four situations, with reduced damage when blocking
- A sitting character takes no damage from a standing opponent’s attacks
- Health bars for both players in the top corners
- Death (fall) animation for the loser and celebration animation for the winner

### Audio

- Background music that plays throughout the fight
- Different impact sounds for light and heavy hits
- A separate death sound for each character
- On a death, the background music stops and the game over sound plays

### Stage

- Animated background characters, including a cheering crowd, shopkeepers selling chicken and a chicken in cage.

---

## Architecture and Design Decisions

The code is modular: **every animation is its own function**, and the character’s current state decides which one runs.

```
Keyboard input ─► bit manipulation ─► character state ─► switch ─► animation function
```

### Character Animations

There are 23 animations for each character, making it 46 animations:

| Group | Animations | Per character |
|---|---|:---:|
| Movement | Idle, walk forward, walk backward, neutral jump, forward jump, backward jump, sit | 7 |
| Defence | Standing block, sitting block | 2 |
| Attacks | Light, medium and heavy punch; light, medium and heavy kick; sitting punch, sitting kick | 8 |
| Damage | Hit while standing, sitting, standing and blocking, sitting and blocking | 4 |
| Result | Death, win celebration | 2 |

### State Representation

States (`IDLE`,`LIGHT_ATTACK`, etc.) are defined as **enums**. Each character has an integer state variable (`key_press_state` and `key_press_state_r`), and player input sets and clears bits in it using those enum values. The result identifies the character’s current state.

### State Dispatch with `switch`

State dispatch uses `switch` rather than `if-else` chains. The states are discrete enum values, which is exactly what `switch` is suited to, and it keeps the many animation functions easy to manage. The performance difference is negligible at this scale, but `switch` gives the compiler a better chance to optimise dispatch (for example with a jump table) as a project grows.

### Game Loop and Animation Timing

Reading input and advancing animation run at different rates:

- **Input** is checked on every iteration of `while (window1.isOpen())`.
- **Animation** advances only when a character’s timer crosses its threshold (5 ms for Chun-Li, 7.5 ms for Ryu), which limits animation work.

```cpp
while (time_frame_accum_c > 5) {
    time_frame_accum_c -= 5;
    // advance Chun-Li's animation
}
```

The characters have different frame counts per animation, so separate timings let them cover the same distance while still looking natural.

**Instant response:** when an input or a hit changes a character’s state, that character’s timer is also primed to the threshold. The new animation starts immediately and then continues at its normal pace.

### Input Rules and Priority

| Input | Behaviour |
|---|---|
| Walk forward / backward, sit, block | Can be held |
| Jumps and attacks | Must be released and pressed again for each use |

- Input that would start a new animation is not registered while one is already playing.
- A held jump or attack key counts once. Other keys keep working, and attacks can still be spammed by pressing repeatedly.
- **Inputs have a hierarchy.** Sit must be released before the character can walk.
- **No attacking while blocking.** The player must release block, attack, then block again, so block cannot be misused.

### Simultaneous Attacks

When both characters attack, the one that reaches its **damage frame** first registers the hit. The opponent’s attack animation is cancelled at once and their hurt animation plays.

### Rendering Pipeline

Sprite textures are kept at a small pixel size to **save video memory**, then scaled up once as a single image:

1. Sprites are drawn at their original size onto a **704×269** `RenderTexture`.
2. A **400×225** region of it is used as the display sprite.
3. That region is scaled to **1920×1080**, a uniform 4.8× scale with no stretching.

### Character Balance

Attacks of the same strength take roughly the same time on both characters, so neither has a built-in speed advantage. This was tuned and verified through hands-on testing.

---

## Engineering Challenges

- **Responsiveness versus consistent timing.** Reading input constantly while animating at fixed intervals, without a delay between pressing a key and seeing the action.
- **Overlapping states.** Deciding which inputs take priority across sitting, blocking, jumping, attacking and being hit.
- **Attack trades.** Resolving two simultaneous attacks by damage frame and interrupting the slower one cleanly.
- **Fairness between characters.** Matching movement distance and attack duration despite different frame counts.

---

## Tech Stack

| Category | Tools |
|---|---|
| Language | C++ |
| Library | SFML (Simple and Fast Multimedia Library) |
| IDE | Visual Studio 2022 |
| Version control | Git / GitHub |

**Concepts applied:** object-oriented and modular design, game loop design, bit manipulation, enum-based state machines, fixed-interval animation timing, hitbox collision detection and render-to-texture scaling.

---

## Future Plans

### Opponent AI (design complete, code in progress)

The AI will add a **player vs computer** mode. It is built on a **Hierarchical Finite State Machine (HFSM) driven by randomised decision trees**:

- The **HFSM** organises behaviour into broad modes, each with its own sub-states.
- **Randomised decision trees** choose the actions within those states, so the opponent is less predictable.

### Controller and Keypad Support

Controller and keypad support will arrive along with the completed AI.

### Roadmap

- [x] Movement, jumps, sit and block
- [x] Punches and kicks, standing and sitting
- [x] Hit detection, damage and health bars
- [x] Sound effects, music and win/death animations
- [x] Player vs Player
- [ ] Opponent AI (player vs computer)
- [ ] Controller and keypad support

---

## Disclaimer

This project is a non-commercial educational recreation developed solely for learning, research and portfolio purposes.

It is not affiliated with, endorsed by or associated with Capcom in any way. All rights to the Street Fighter franchise, characters, artwork, music and original game assets belong to Capcom. I do not own any of these rights.

Sprites, sounds and reference materials were obtained from publicly available online sources and are used only for educational and demonstration purposes.

This repository is not intended for sale, monetisation or any other commercial use.
