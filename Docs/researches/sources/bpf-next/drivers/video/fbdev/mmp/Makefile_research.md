# Research: sources/bpf-next/drivers/video/fbdev/mmp/Makefile

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/mmp/Makefile`
Top-level build file for the MMP display subsystem. It builds `mmp_disp.o` from `core.o` and always descends into `hw/`, `panel/`, and `fb/` when `CONFIG_MMP_DISP` is enabled, showing the subsystem is intentionally layered.
