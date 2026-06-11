# Research: sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_Ti3026.c

Source group: `group-003487-5a8f85886551`
Grouped report: `Docs/researches/groups/group-003487-5a8f85886551_research.md`

## `sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_Ti3026.c`
Purpose: DAC/output backend for Millennium/Millennium II boards using the TI TVP3026 RAMDAC. Important symbols: large TVP3026 register map, `Ti3026_calcclock()`, `Ti3026_setpclk()`, `ti3026_setMCLK()`, `Ti3026_preinit/reset/init/restore()`, and exported `matrox_millennium`. Dependencies/integration: consumes base driver abstractions, VGA restore/init helpers, and hardware state storage in `matrox_hw_state`; selected by board table entries for early Matrox devices. Risks/study notes: PLL reprogramming is slow and temporarily reroutes clocks, code depends on RAMDAC revision/interleave quirks, and many register values are empirically chosen rather than self-explanatory.
