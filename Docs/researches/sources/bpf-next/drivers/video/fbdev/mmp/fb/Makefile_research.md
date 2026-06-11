# Research: sources/bpf-next/drivers/video/fbdev/mmp/fb/Makefile

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/mmp/fb/Makefile`
Simple build file that turns `mmpfb.o` on under `CONFIG_MMP_FB`. No extra conditionals are visible, so all framebuffer frontend logic lives in one translation unit.
