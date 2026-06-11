# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-g2d/Makefile

Source group: `group-002212-580b42f2191d`
Grouped report: `Docs/researches/groups/group-002212-580b42f2191d_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-g2d/Makefile`
- Purpose: object composition for the G2D driver.
- Important symbols/configuration: `s5p-g2d-objs := g2d.o g2d-hw.o`, `obj-$(CONFIG_VIDEO_SAMSUNG_S5P_G2D) += s5p-g2d.o`.
- Dependencies/integration: stitches the ioctl/m2m logic and the MMIO helper layer into one loadable driver.
- Risks/study notes: no optional per-SoC split objects here; runtime variant selection happens in code.
