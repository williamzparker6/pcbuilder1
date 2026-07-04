# Improved Prompt: 3D PC Builder Simulator

## Original prompt

> Make a 3D PC Builder Simulator

## Improved prompt

Build an interactive 3D PC Builder Simulator as a single-page web app using Three.js, delivered as one self-contained HTML file with no build step and no backend.

**Core experience**

- Show an open PC case in 3D that the user can orbit, pan, and zoom with the mouse (OrbitControls-style camera).
- A sidebar catalog lists parts by category: CPU, CPU cooler, motherboard, RAM, GPU, storage, PSU, and case fans. Include 3–4 realistic options per category with name, price, and key specs (e.g. socket, wattage, RAM type, physical size).
- Clicking a part installs it into its slot in the case with a short animation. Valid slots glow when a compatible part is selected; installed parts can be clicked to remove them.
- Use simple placeholder geometry (labeled boxes, cylinders, extrusions) with distinct colors and materials — recognizable silhouettes matter more than photorealism.

**Compatibility and feedback**

- Enforce real compatibility rules and surface violations as clear inline warnings rather than silently blocking:
  - CPU socket must match the motherboard.
  - RAM type (DDR4 vs DDR5) must match the motherboard.
  - PSU wattage must cover the estimated total draw (show a live wattage meter).
  - GPU length and cooler height must fit the selected case.
- Show a running build summary: total price, estimated power draw, and a simple performance score (e.g. weighted sum of CPU + GPU tiers) that updates as parts change.
- A "Complete Build" state: when every required part is installed and compatible, close the case side panel, spin up the fans, and turn on RGB lighting as a payoff animation.

**Polish and constraints**

- Nice-to-have if time permits: an exploded-view toggle that spreads installed parts out on animated offsets.
- Ambient plus directional lighting, soft shadows, and a subtle environment so materials read well.
- Must run at 60fps on a mid-range laptop; keep total scene complexity modest.
- Load Three.js from a CDN; everything else (data, styles, logic) lives inline in the one HTML file.
- Works in current Chrome/Firefox/Safari with no console errors.

**Acceptance criteria**

1. I can assemble a full, compatible PC from the catalog and reach the "Complete Build" celebration.
2. I can create at least two distinct compatibility errors (wrong socket, undersized PSU) and see specific warning messages explaining each.
3. Camera controls, part install/remove animations, and the price/wattage/performance summary all work without page reloads.

## Why this version is better

| Weakness in the original | How the improved prompt fixes it |
| --- | --- |
| No tech stack or delivery format | Specifies Three.js, single HTML file, CDN, no backend — removes an entire round of clarifying decisions |
| "Simulator" is ambiguous | Defines the actual gameplay loop: pick parts → install into slots → satisfy compatibility → completion payoff |
| No scope boundary | Explicitly allows placeholder geometry and caps catalog size, preventing a stall on 3D modeling |
| No definition of done | Three concrete acceptance criteria that can each be verified by hand |
| No domain rules | Names the exact compatibility rules (socket, RAM type, wattage, clearances) so the sim teaches something real |
