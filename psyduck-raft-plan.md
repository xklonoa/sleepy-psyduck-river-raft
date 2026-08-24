# Sleepy Psyduck River Raft — Game Plan

## Concept
A vertical **white-water rafting** endless runner. You play as a sleeping Psyduck on a floaty, drifting downstream. Rocks come at you from upstream; fish jump out of the water for heals. Survive as long as you can.

Tone: cute, light, SNES-style river racing.

---

## Core Loop
1. Float downstream (camera fixed; world scrolls top → bottom).
2. Steer left/right to dodge rocks.
3. Open mouth to catch jumping fish → heal 1 HP.
4. Hit a rock → lose 1 HP. At 0 HP, floaty explodes and Psyduck sinks → game over.
5. Score rises with time alive (+ bonus for fish).

---

## Modes

| Mode | Screen | Rules |
|------|--------|--------|
| **Single Player** | 420×720 | Solo survival. Highest score. |
| **2P Split Screen** | 840×720 | Side-by-side, same obstacle pattern. Independent HP/score. Match ends when **both** are out. Winner = higher score. |
| **2P Shared Battle** | 840×720 | Same river. Players can **bump** each other. Match ends when one is out → **last player standing** wins. |

---

## Controls

| Action | P1 | P2 |
|--------|----|----|
| Steer left / right | A / D | ← / → |
| Open mouth | Space | Enter |
| Restart match | R | R |
| Title menu | Esc or M | Esc or M |

**Steering:** Tap same direction up to **3 times** for stronger turn (1 = light, 2 = medium, 3 = strong). Tap the other way to straighten.

**Touch/mouse (single):** Side of duck = steer; tap duck = mouth.

---

## Systems

### Health
- 3 HP (hearts).
- Rock hit: −1 HP, short invincibility + shake.
- Fish catch (mouth open): +1 HP (max 3), +50 score.
- 0 HP → explode → sink → out. Score freezes.

### Obstacles & collectibles
- **Rocks:** Spawn upstream, drift toward the player (~5% slower than early versions). Shared pattern in multiplayer.
- **Fish:** Jump out of the water; catch while mouth is open briefly.

### Shared Battle only
- Collision: strong knockback so players fly apart.
- Bump sound on contact.
- Last survivor wins immediately.

### Audio (Web Audio, no external files)
- Title: upbeat watery melody (starts after first click/key).
- In-game: soft stream ambience.
- SFX: rock hit, fish splash, fish eat, player bump.

### Visuals
- Animated sky + clouds.
- Parallax canyon walls.
- 3D-ish water (perspective flow, currents, foam, sparkles).
- Wake behind floaties.
- Yellow floaty (P1) / blue floaty (P2).

---

## UI Flow
1. **Title menu** — pick mode (click button or ↑↓ + Enter).
2. **Gameplay** — HUD: hearts, score, controls hint.
3. **Results** — winner / score.
   - **R** → same mode again  
   - **Esc / M** → title  
   - Click upper area → restart; lower → menu  

---

## Technical
- Single file: `artifacts/psyduck-raft.html`
- HTML5 Canvas + `requestAnimationFrame`
- No external assets (procedural art + Web Audio)
- Runs in browser (PC recommended for 2P keyboard)

---

## Possible next steps (optional)
- Difficulty tiers / speed ramps
- Power-ups (shield, slow-mo)
- Local high score save
- More obstacle types (logs, whirlpools)
- Pause menu
- Mobile dual-touch controls for Shared Battle
