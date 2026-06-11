# Research: sources/bpf-next/drivers/media/usb/au0828/Makefile

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/au0828/Makefile`
- Purpose: object composition for the AU0828 driver family.
- Important symbols/config: core always includes `core`, `i2c`, `cards`, and `dvb`; analog files `video`/`vbi` are only added when `CONFIG_VIDEO_AU0828_V4L2=y`, and RC only when `CONFIG_VIDEO_AU0828_RC=y`.
- Integration role: builds a monolithic `au0828.o` with optional analog and RC pieces.
- Risks/study notes: analog support is compiled only for the boolean `=y` case, not `=m`, matching the Kconfig dependency shape.
