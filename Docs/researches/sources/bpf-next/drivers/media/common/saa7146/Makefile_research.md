# Research: sources/bpf-next/drivers/media/common/saa7146/Makefile

Source group: `group-002101-0ee8eb8c0928`
Grouped report: `Docs/researches/groups/group-002101-0ee8eb8c0928_research.md`

## `sources/bpf-next/drivers/media/common/saa7146/Makefile`
- Purpose: object composition for SAA7146 common code.
- Important symbols: `saa7146-objs := saa7146_i2c.o saa7146_core.o`; `saa7146_vv-objs := saa7146_fops.o saa7146_video.o saa7146_hlp.o saa7146_vbi.o`.
- Dependencies: tied to `CONFIG_VIDEO_SAA7146` and `CONFIG_VIDEO_SAA7146_VV`.
- Integration role: builds core and video/VBI support as separate modules/objects, mirroring the Kconfig split.
- Risks: file grouping shows `saa7146_hlp.c` is only present with VV support, even though it contains core capture-engine programming logic.
- Study notes: useful map for understanding which files form the minimal PCI/I2C core versus the full V4L2 stack.
