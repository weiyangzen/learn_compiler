# Research: sources/bpf-next/drivers/media/platform/broadcom/Kconfig

Source group: `group-002182-97a4394f1639`
Grouped report: `Docs/researches/groups/group-002182-97a4394f1639_research.md`

## `sources/bpf-next/drivers/media/platform/broadcom/Kconfig`
- Defines `CONFIG_VIDEO_BCM2835_UNICAM`, a tristate for the BCM283x/BCM271x Unicam capture driver.
- Depends on `ARCH_BCM2835 || COMPILE_TEST`, `COMMON_CLK`, `PM`, and `VIDEO_DEV`.
- Selects `MEDIA_CONTROLLER`, `V4L2_FWNODE`, `VIDEO_V4L2_SUBDEV_API`, and `VIDEOBUF2_DMA_CONTIG`, matching the driver’s graph-based multi-entity design.
- Integration role: build gate for `bcm2835-unicam.o`.
