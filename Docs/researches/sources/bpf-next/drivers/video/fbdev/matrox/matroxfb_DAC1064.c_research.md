# Research: sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_DAC1064.c

Source group: `group-003487-5a8f85886551`
Grouped report: `Docs/researches/groups/group-003487-5a8f85886551_research.md`

## `sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_DAC1064.c`
Purpose: DAC/output backend for Mystique/G100/G200/G400/G450-class cards, covering pixel/memory clock setup, DAC register image construction, global output routing, and board-specific `matrox_switch` implementations. Important symbols: `DAC1064_global_init()/restore()`, `DAC1064_init_1/2()`, `g450_set_plls()`, `MGAG100_preinit/reset/init/restore`, `MGA1064_*` paths, and exported `matrox_mystique`/`matrox_G100`. Dependencies/integration: depends heavily on `matroxfb_base.h`, accelerator/VGA helpers, and optional `g450_pll` routines; it is the low-level hardware switch selected by `matroxfb_base.c` board tables. Risks/study notes: dense register programming with many undocumented bit meanings, several comments acknowledge uncertain behavior, and different chip families share code paths with conditional behavior that is easy to misread.
