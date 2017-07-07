## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
The goal of Miss Me With That is to throw the ball to the opposing player's side by the time it reaches the ground.

#### Gameplay Mechanics
Each player taps the phone at the opposing side, and if the ball is on their half of the screen when they do, the ball is thrown with a velocity in the other direction and up. As the total number of taps increases, the difficulty does, too, because the overall gravity downwards and impulse delivered increases. When the ball makes contact with the bottom of the screen, the game is over, and one of the players has won. 

#### Level Design
A typical level might have two buttons (one at each side to tap), with a ball sprite starting in the center of the screen.

[Back to top ^](#)

---

### Technical

#### Scenes
* GameScene

#### Controls/Input
The player taps either the button on their side or simply their side of the screen to boost the ball. A start button will be pressed to initialize the game, with a countdown to make the starting throw fairly won.

#### Classes/SKS
* Classes
  * GameScene.swift
  * Button.swift
* SKS
  * Ground.sks
  * Action.sks
  * GameScene.sks

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Day 1
_playable build_
* Build core game mechanic - [3 hours]
   
#### Day 2
_finishing playable build_
* [goals for the week, should be finishing a playable game]
* Finish the core game mechanic, adjust scaling/difficulty - [all day]

#### Day 3
_add polish_
* Make and design assets, etc. - [4 hours]
   * Creation - [2 hours]
   * Implementation - [2 hours]

[Back to top ^](#)