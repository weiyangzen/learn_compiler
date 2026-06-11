# Research: sources/bpf-next/drivers/video/fbdev/macmodes.h

Source group: `group-003487-5a8f85886551`
Grouped report: `Docs/researches/groups/group-003487-5a8f85886551_research.md`

## `sources/bpf-next/drivers/video/fbdev/macmodes.h`
Purpose: shared ABI-style header for Mac video mode numbers, color mode numbers, NVRAM offsets, and helper prototypes. Important symbols: `VMODE_*`, `CMODE_*`, `NV_VMODE`, `NV_CMODE`, plus exported helper declarations. Dependencies/integration: included by `macmodes.c` and conditionally by Matrox PowerMac code to translate platform NVRAM/default mode settings into fbdev vars. Risks/study notes: the numeric `VMODE_*` values are intended to match Apple conventions, so reordering or renumbering would break compatibility assumptions.
