# Dusk

A dark theme in soft blue-violet: a deep indigo ground, lavender text, and pastel ANSI colors that stay readable without glowing.

## The file

`themes/dusk.json`, the terminal's colors only:

- background `#1b1d2e`, foreground `#c9cce6`, selection `#33365a`, cursor `#c9cce6`
- ANSI 0 to 7: `#2a2d45` `#f0788c` `#8fd6a4` `#e9c77d` `#7fa6f5` `#c19af0` `#78d0dc` `#c9cce6`
- ANSI 8 to 15: `#5b5f85` `#ff95a6` `#a8e6ba` `#f5d897` `#9dbcff` `#d4b4fa` `#96e0ea` `#f2f3fb`

## How it should feel

- Low contrast between the ground and selection, so a selection reads as a tint, not a block.
- Red and green are pink and mint, never pure.
- Bright colors (8 to 15) are the same hue a step lighter.

## Check

`git status`, `git diff` and a test run's output all read at a glance; the cursor shows on the ground.
