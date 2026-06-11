# Research: sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_misc.h

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_misc.h`
Public header for the shared Matrox misc helpers, exposing PLL calculation, VGA init/restore, and BIOS reading, plus an inline `PLL_calcclock()` wrapper bound to `minfo->features.pll`. It is the narrow API surface that other Matrox components include to reuse the common timing/PLL and hardware-state logic.
