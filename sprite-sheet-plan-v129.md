# VECTOR SIEGE v12.9 Sprite Sheet Plan

This is the first production-ready sprite plan for the current game build. The goal is to improve game feel quickly without creating an oversized asset pipeline.

## Art Direction

- Tone: premium sci-fi defense sim with bio-mechanical enemies
- Readability first: silhouettes must stay clear on a small mobile screen
- Keep shapes bold and high-contrast against dark boards
- Prefer stylized 2D sheet animation over semi-realistic rendering
- Keep enemy animation more organic and twitchy
- Keep tower animation more mechanical and deliberate

## Best First Batch

Build these first, in this order:

1. Enemy sprite sheets: `swarm`, `swift`, `brute`, `boss`
2. Core FX sheets: hit spark, muzzle flash, EMP burst, death burst
3. Tower sheets: `auto`, `sniper`, `pulse`
4. Premium menu/UI FX: unlock pulse, codex reveal, shard flare

That gives the biggest payoff without forcing a full art rewrite.

## Repository Structure

```text
assets/
  sprites/
    enemies/
    towers/
    fx/
    ui/
  data/
    sprite-manifest.json
```

## File Naming

Use predictable names:

```text
enemy_swarm_idle_64.png
enemy_swarm_move_64.png
enemy_boss_telegraph_128.png
tower_auto_idle_96.png
tower_auto_fire_96.png
fx_hit_spark_64.png
fx_emp_burst_128.png
ui_unlock_pulse_128.png
```

If you export metadata per sheet:

```text
enemy_swarm_move_64.json
tower_pulse_fire_96.json
```

## Technical Spec

- Format: `PNG` for alpha-safe source control, optionally `WebP` for runtime later
- Background: transparent
- Layout: uniform grid
- Frame order: left to right, top to bottom
- Anchor point: center-bottom for enemies, center for FX, center-bottom for towers
- Padding: 2 to 4 px around each frame
- Scale target:
  - enemies: authored at `64x64`
  - large enemies and bosses: `96x96` or `128x128`
  - towers: `96x96`
  - small FX: `64x64`
  - large bursts/UI reveals: `128x128`

## Runtime Rules

Keep the runtime simple:

- One base loop per enemy for movement
- One optional sheet for special states like `hit`, `telegraph`, or `death`
- Towers should use small reusable animation sets:
  - `idle`
  - `fire`
  - `upgradePulse` if needed later
- Branch upgrades should mostly use overlays or color swaps, not whole new tower bodies

That avoids needing 20+ unique tower sheets immediately.

## Enemy Production List

### 1. Swarm

- Role in game: default bio-tech grunt
- Sheet set:
  - `enemy_swarm_move_64.png`
  - `enemy_swarm_death_64.png`
- Size: `64x64`
- Frames:
  - move: 8
  - death: 6
- Animation notes:
  - skittering legs
  - slight body bob
  - glowing core pulse every loop
- Palette:
  - flesh red
  - infected pink
  - dark maroon legs

### 2. Swift

- Role in game: fast flanker
- Sheet set:
  - `enemy_swift_move_64.png`
  - `enemy_swift_death_64.png`
- Size: `64x64`
- Frames:
  - move: 8
  - death: 5
- Animation notes:
  - sharper forward lean
  - quick tail or spine flick
  - higher cadence than swarm
- Palette:
  - toxic green
  - pale mint highlights

### 3. Brute

- Role in game: heavy armored pusher
- Sheet set:
  - `enemy_brute_move_96.png`
  - `enemy_brute_hit_96.png`
  - `enemy_brute_death_96.png`
- Size: `96x96`
- Frames:
  - move: 6
  - hit: 3
  - death: 6
- Animation notes:
  - slower stomp cycle
  - shoulder plating shift
  - weighty recoil on hit
- Palette:
  - burnt tan
  - rust armor
  - dark core vents

### 4. Boss

- Role in game: mini-boss surge threat
- Sheet set:
  - `enemy_boss_move_128.png`
  - `enemy_boss_telegraph_128.png`
  - `enemy_boss_hit_128.png`
  - `enemy_boss_death_128.png`
- Size: `128x128`
- Frames:
  - move: 6
  - telegraph: 8
  - hit: 3
  - death: 8
- Animation notes:
  - slow hovering or rolling mass
  - glowing surge buildup for aura pulse
  - visible side armatures to match current silhouette
- Palette:
  - command gold
  - infected crimson
  - blackened metal

## Tower Production List

Use base-body sheets first. Branches can be represented with tint, muzzle FX, or one small overlay sheet.

### 1. Auto Turret `AT-01`

- Role: lane suppressor
- Sheet set:
  - `tower_auto_idle_96.png`
  - `tower_auto_fire_96.png`
- Size: `96x96`
- Frames:
  - idle: 6
  - fire: 6
- Animation notes:
  - subtle servo scan on idle
  - recoil kick on fire
  - optional dual-barrel overlay for `Barrage`
  - heavier barrel glow overlay for `Piercer`

### 2. Rail Sniper `RS-4`

- Role: precision hunter
- Sheet set:
  - `tower_sniper_idle_96.png`
  - `tower_sniper_fire_96.png`
- Size: `96x96`
- Frames:
  - idle: 6
  - fire: 5
- Animation notes:
  - capacitor hum or rail charge
  - strong single recoil frame
  - barrel glow pulse before shot

### 3. Pulse Cannon `PC-7`

- Role: area denial
- Sheet set:
  - `tower_pulse_idle_96.png`
  - `tower_pulse_fire_96.png`
- Size: `96x96`
- Frames:
  - idle: 6
  - fire: 7
- Animation notes:
  - ring chamber spin
  - expanding energy pulse
  - one bright release frame timed to splash burst

### Phase 2 Towers

These are worth doing after the first batch:

- `Cryo Node` `CN-3`
- `Flame Emitter` `FE-5`
- `Arc Tower` `AR-9`
- `Command Relay` `CR-2`
- `Extractor` `EX-8`

Recommendation:

- `Cryo`, `Flame`, and `Arc` get full animated sheets
- `Relay` and `Extractor` can often look premium with lighter idle loops plus separate aura or economy FX

## FX Production List

These are extremely high value because they can be reused everywhere.

### Combat FX

- `fx_muzzle_auto_64.png`
  - 6 frames
  - cyan ballistic pop

- `fx_muzzle_sniper_64.png`
  - 5 frames
  - narrow violet-white flash

- `fx_muzzle_pulse_64.png`
  - 6 frames
  - orange-white expanding ring

- `fx_hit_spark_64.png`
  - 6 frames
  - universal hit spark

- `fx_death_burst_flesh_64.png`
  - 6 frames
  - standard enemy death burst

- `fx_death_burst_boss_128.png`
  - 8 frames
  - larger bio-mech rupture

### Ability FX

- `fx_emp_burst_128.png`
  - 8 frames
  - radial cyan shock ring with scan lines

- `fx_arc_chain_96.png`
  - 6 frames
  - short looping electricity segment

- `fx_cryo_shatter_64.png`
  - 6 frames
  - ice shard bloom

- `fx_burn_tick_64.png`
  - 5 frames
  - ember lick or flame spit

### UI FX

- `ui_unlock_pulse_128.png`
  - 8 frames
  - used when research completes

- `ui_shard_flare_64.png`
  - 6 frames
  - shard pickup or shard counter accent

- `ui_codex_reveal_128.png`
  - 8 frames
  - subtle scan sweep for codex cards

## Manifest Shape

Use a very small manifest so the game can load sheets consistently later:

```json
{
  "enemy_swarm_move": {
    "src": "assets/sprites/enemies/enemy_swarm_move_64.png",
    "frameWidth": 64,
    "frameHeight": 64,
    "frames": 8,
    "fps": 12,
    "anchor": { "x": 0.5, "y": 0.82 },
    "loop": true
  }
}
```

Recommended defaults:

- enemy move loops: `10-12 fps`
- tower idle loops: `6-8 fps`
- tower fire loops: `12-16 fps`
- short FX bursts: `14-18 fps`

## Minimal First Delivery

If we want the smallest possible repo upload that still changes the feel of the game, ship this:

1. `enemy_swarm_move_64`
2. `enemy_swift_move_64`
3. `enemy_brute_move_96`
4. `enemy_boss_move_128`
5. `enemy_boss_telegraph_128`
6. `tower_auto_fire_96`
7. `tower_sniper_fire_96`
8. `tower_pulse_fire_96`
9. `fx_hit_spark_64`
10. `fx_emp_burst_128`
11. `fx_death_burst_flesh_64`
12. `fx_death_burst_boss_128`

That is the best cost-to-payoff package.

## Research and Unlock Tie-In

Because v12.9 now has meta progression, we can align art delivery with unlock pacing:

- Starter towers:
  - `Auto Turret`
  - `Rail Sniper`
  - `Pulse Cannon`
  - `Extractor`

- Research after 1 clear:
  - `Cryo Node`
  - `Flame Emitter`

- Research after 2 clears:
  - `Arc Tower`
  - `Command Relay`

This means the art pack can also roll out in waves without feeling incomplete.

## Recommendation

If we do one disciplined pass, I would build:

1. Enemy sheets
2. Core combat FX
3. Fire animations for `Auto`, `Sniper`, and `Pulse`
4. One premium UI FX set for unlocks

That gives us a strong repo-ready foundation and keeps the next implementation step manageable.
