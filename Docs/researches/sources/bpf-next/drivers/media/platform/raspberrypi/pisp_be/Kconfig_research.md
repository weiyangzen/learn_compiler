# Research: sources/bpf-next/drivers/media/platform/raspberrypi/pisp_be/Kconfig

Source group: `group-002201-84d0a45812c1`
Grouped report: `Docs/researches/groups/group-002201-84d0a45812c1_research.md`

## `sources/bpf-next/drivers/media/platform/raspberrypi/pisp_be/Kconfig`
- Purpose: Kconfig entry for the Raspberry Pi PiSP Back End ISP driver.
- Important configuration: `CONFIG_VIDEO_RASPBERRYPI_PISP_BE` depends on platform V4L2/media support and `PM`, and selects media-controller plus vb2 DMA-contig support.
- Integration role: gates compilation of the `pisp-be` module.
