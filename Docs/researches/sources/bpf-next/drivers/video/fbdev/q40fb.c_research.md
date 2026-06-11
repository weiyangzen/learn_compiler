# Research: sources/bpf-next/drivers/video/fbdev/q40fb.c

Source group: `group-003495-ba828025cfd1`
Grouped report: `Docs/researches/groups/group-003495-ba828025cfd1_research.md`

## `sources/bpf-next/drivers/video/fbdev/q40fb.c`
- Purpose: Minimal framebuffer driver for the Q40 platform using a statically mapped physical screen region.
- Important symbols/config:
  - Fixed screen description in `q40fb_fix` and default mode in `q40fb_var`.
  - `Q40_PHYS_SCREEN_ADDR` is the hard-coded framebuffer physical base.
  - Only custom fb op is `q40fb_setcolreg()`, which fills pseudo-palette entries for truecolor.
- Dependencies/integration:
  - Depends on Q40 platform detection (`MACH_IS_Q40`) and `master_outb(..., DISPLAY_CONTROL_REG)` from Q40 platform headers.
  - Uses a synthetic `platform_device` plus matching `platform_driver`; no DT/resources/IRQ flow.
  - Exposes a simple fbdev instance with `screen_base` pointing directly at the mapped physical address.
- Risks:
  - No remove path; module init registers both driver and device and leaves teardown implicit.
  - Assumes framebuffer memory is already mapped by platform setup.
  - Color layout in `q40fb_var`/`setcolreg()` is unusual and worth double-checking if color correctness matters.
- Study notes:
  - This is a good contrast file: almost no dynamic programming, just static mode + registration.
  - Most of the logic is in probe and palette setup.
