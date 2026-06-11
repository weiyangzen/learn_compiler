# Research: sources/bpf-next/drivers/video/fbdev/matrox/Makefile

Source group: `group-003487-5a8f85886551`
Grouped report: `Docs/researches/groups/group-003487-5a8f85886551_research.md`

## `sources/bpf-next/drivers/video/fbdev/matrox/Makefile`
Purpose: Kbuild wiring for Matrox fbdev subcomponents. Important symbols/configuration: `CONFIG_FB_MATROX`, `CONFIG_FB_MATROX_G`, `CONFIG_FB_MATROX_I2C`, `CONFIG_FB_MATROX_MAVEN`, and `my-obj-*` indirection so G450 objects are folded into the base driver when enabled. Dependencies/integration: controls which PLL, dual-head, I2C, and TV-out pieces are linked into the final module set. Risks/study notes: `matroxfb_crtc2.o` can be pulled from two configs, so Kbuild object composition matters for avoiding duplication assumptions.
