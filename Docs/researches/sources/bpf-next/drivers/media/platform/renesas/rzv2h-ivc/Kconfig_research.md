# Research: sources/bpf-next/drivers/media/platform/renesas/rzv2h-ivc/Kconfig

Source group: `group-002203-94bf06f6a6f9`
Grouped report: `Docs/researches/groups/group-002203-94bf06f6a6f9_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rzv2h-ivc/Kconfig`
- Purpose: build-time symbol for the Renesas RZ/V2H(P) Input Video Control block driver.
- Important symbols: `VIDEO_RZV2H_IVC`.
- Dependencies/config: requires platform V4L drivers, V4L2 core, Renesas arch or `COMPILE_TEST`, `OF`, and `PM`; selects DMA-contig vb2, media controller, and subdev API.
- Integration role: indicates this driver is MC/subdev-based and power-managed, matching the source layout.
- Study notes: the help text and selects imply a capture pipeline with both subdevice and video-node pieces, consistent with the `Makefile`.
