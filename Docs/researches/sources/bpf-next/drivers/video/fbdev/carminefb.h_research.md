# Research: sources/bpf-next/drivers/video/fbdev/carminefb.h

Source group: `group-003481-6126cdebb91e`
Grouped report: `Docs/researches/groups/group-003481-6126cdebb91e_research.md`

## `sources/bpf-next/drivers/video/fbdev/carminefb.h`
- Configuration header for Carmine: BAR indices, display-memory sizing, display-selection bits, and compile-time DRAM initialization constants for two board configurations.
- Integration role: `carminefb.c` consumes these macros directly during probe and DRAM bring-up; `CARMINE_DISPLAY_MEM` and `CARMINE_TOTAL_DISPLAY_MEM` define the memory window the driver maps and slices per display.
- Risks/study notes: the file assumes one of the config blocks is selected by Kconfig; the guard names are inconsistent (`CONFIG_FB_CARMINE_DRAM_EVAL` vs `CONFIG_CARMINE_DRAM_CUSTOM`), which is worth verifying; display memory is sized around the largest supported built-in mode only.
