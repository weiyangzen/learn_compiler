# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_lvds_pll.c

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_lvds_pll.c`
- Purpose: Simple LVDS PLL clock provider for MDP4 LCDC/LVDS.
- Important symbols: `struct mdp4_lvds_pll`; `freqtbl[]` holds per-rate register programming; `find_rate()` selects the nearest supported table entry; `mdp4_lvds_pll_enable()` resets/programs PLL and busy-waits for lock; `mdp4_get_lcdc_clock()` registers the PLL HW and falls back to using it directly if `"lcdc_clk"` is absent.
- Dependencies/integration: Hooks into common clock framework, DT clock provider APIs, and MDP4 MMIO access.
- Risks: visible frequency table has only one entry, so rate support is extremely narrow; PLL lock wait has no timeout and can spin forever on broken hardware.
- Study notes: This file matters mostly for legacy LVDS bring-up; it is isolated from the rest of the modeset path except through the clock handle returned to the LCDC encoder.
