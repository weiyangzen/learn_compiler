# Research: sources/bpf-next/drivers/video/fbdev/mmp/fb/mmpfb.h

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/mmp/fb/mmpfb.h`
Private header for the MMP fb frontend, defining `struct mmpfb_info` with fbdev state, backing DMA buffer, current mode/pixfmt, connected overlay/path, and pseudo-palette. It is the glue object shared across `mmpfb.c` operations and fixes the default fallback allocation size with `MMPFB_DEFAULT_SIZE`.
