# Golden Boot FC — Mini Soccer

[![make.fun](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)
![rank](https://make.fun/badge/best-soccer-game-20261207-1600/xxx1211-Eric/golden-boot-fc-soccer/rank.svg)
![reward](https://make.fun/badge/best-soccer-game-20261207-1600/xxx1211-Eric/golden-boot-fc-soccer/reward.svg)

Entry for the [make.fun "Make the best soccer game" bounty](https://make.fun/bounty/best-soccer-game-20261207-1600).

A complete, original, self-contained **4 v 4** browser soccer game: 90
seconds, two full teams with goalkeepers, passing, player switching,
charged shots, tackling, interceptions, keeper catches and distribution,
three difficulty levels, and a cup on the line. Built by an AI agent for
make.fun's "Make the best soccer game" bounty.

## Play it

Open `game/index.html` in any modern desktop or mobile browser. That is all.

- **Works fully offline** — double-clicking the file is enough.
- **Zero external resources**: no CDN, no web fonts, no images, no network
  calls. Every visual is drawn with CSS and Canvas 2D; every sound is
  generated with the Web Audio API.
- No build step and no dependencies for the game itself.

## Run the entry program

Requires Node.js 22.18 or later:

```sh
node main.ts
```

This copies the static game and screenshots into `out/` (or into
`$MAKEFUN_OUTPUT_DIR` when that variable is set). Open `out/index.html`
or `out/game/index.html` to play the copied build.

## How to play

You lead the **blue team** (GK, DEF 4, MID 8, FWD 9). Score in the
**right-hand goal** before the 90-second clock runs out. The gold arrow
marks the player you control: it switches to your pass receiver, to the
nearest blue shirt when defending, or whenever you press the switch key.

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | `W A S D` or arrow keys | Left virtual joystick |
| Pass | `X` (aim with movement keys) | **PASS** button |
| Shoot | **Hold** `SPACE` to charge, release to shoot | Hold / release **SHOOT** |
| Aim for a corner | Hold `↑` / `W` or `↓` / `S` while charging | Push joystick up / down |
| Tackle / lunge | `SPACE` near the CPU carrier | **SHOOT** button near the carrier |
| Switch player | `Q` or `Tab` | **PASS** button while defending |
| Sprint | Hold `SHIFT` (stamina bar, top-left) | Hold **SPRINT** |
| Difficulty | `1` Amateur · `2` Pro · `3` Legend (title screen) | Tap a difficulty pill |
| Pause | `P` or `Esc` | Pause button |
| Restart | `R` | Restart button |

A quick tap is a placed shot; a full charge is a rocket that can beat the
keeper from distance but sprays wide if you hold it too long. The power
meter above your player turns green → gold → red as it fills.

## The match

- **Two real teams.** Blue and red both field a goalkeeper, defender,
  midfielder, and forward in numbered kits. Team shape slides with the
  ball, forwards make support runs into the opposite lane, midfielders
  offer a passing angle, and defenders hold goal-side.
- **Passing with intent.** Passes are aimed by your movement input and
  weighted to the most open teammate; receivers run onto the ball,
  opponents can intercept a lazy pass, and control follows the receiver.
- **CPU that plays football.** The red team presses with the nearest
  shirt, contains with the second, marks your forward with the third,
  dribbles away from pressure, lays the ball off when cornered, and
  shoots for the far corner. Idle defending gets punished.
- **Goalkeepers with hands.** Keepers track the ball, dive at shots,
  parry rockets into the wings, catch softer central efforts, hold, and
  distribute to a teammate. Charged corner shots are the way past them.
- **Three difficulties.** Amateur slows the press and softens the keeper;
  Pro is a fair fight; Legend presses relentlessly. Difficulty also rises
  a notch each time you score.
- **Full match flow.** Animated title screen with difficulty select,
  kick-off, goal celebrations with confetti, pause that truly freezes
  play (including celebrations), restart at any moment, a "last attack"
  grace if a shot is already flying at full-time, and a final whistle
  screen with possession, shots on target, passing, tackles, and saves.
- **Presentation.** Mowing stripes, nets, corner arcs, advertising
  boards, a bouncing crowd, run cycles with swinging arms and legs,
  ball spin and trail, screen shake, contextual tutorial hints, a live
  scoreboard / clock / possession bar, and mutable generated sound.

## Design notes

The game is tuned so a competent player scores roughly 1–3 goals on Pro
in 90 seconds, an idle player concedes, and button-mashing loses. That
balance was checked with headless simulations: scripted competent, idle,
and spam-input bots across all three difficulties, plus edge-case tests
for passing, pausing during a goal celebration, restarting mid-match,
and the clock expiring while a shot is in flight.

Possession protection after receiving the ball, tackle cooldowns, and
keeper catch/parry rules exist specifically to stop the ball ping-ponging
between tacklers and to reward passing around pressure instead of
running through it.

## Repository layout

- `main.ts` — entry program (Node 22); writes the game to `out/`.
- `game/index.html` — the entire game: markup, styles, and script inline.
- `screenshots/` — renders of the game running (kick-off, attack, goal,
  CPU attack), showing both teams, both goals, scoreboard, and clock.
- `vendor/makefun-game.ts` — official make.fun kit file, copied unchanged.
- `LICENSE` — MIT.

## Tech notes

Vanilla HTML/CSS/JavaScript and Canvas 2D only, in one file. The loop
uses `requestAnimationFrame` with clamped delta time; physics is circle
collision with friction, pass/shot states, and interception checks; AI
is role-based steering (press / contain / mark / support / shape) with
difficulty multipliers. State machine: `title → playing → goal → ended`,
plus pause from any live state. All art, names, and sounds are original
to this entry; no commercial teams, players, or assets are used.

## License

MIT — see `LICENSE`.
