# Research: sources/bpf-next/drivers/media/platform/microchip/Kconfig

Source group: `group-002191-cf99e61c89bf`
Grouped report: `Docs/researches/groups/group-002191-cf99e61c89bf_research.md`

## `sources/bpf-next/drivers/media/platform/microchip/Kconfig`
Kconfig wiring for Microchip media platform drivers. It exposes three user-visible drivers: `VIDEO_MICROCHIP_ISC`, `VIDEO_MICROCHIP_XISC`, and `VIDEO_MICROCHIP_CSI2DC`, plus hidden common code `VIDEO_MICROCHIP_ISC_BASE`. Important configuration dependencies are V4L platform/media core, `VIDEO_DEV`, `COMMON_CLK`, AT91 or `COMPILE_TEST`, and selected helpers like `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `VIDEOBUF2_DMA_CONTIG`, `REGMAP_MMIO`, and `V4L2_FWNODE`. Integration role: it splits product-specific frontends (`ISC`, `XISC`) from shared ISC infrastructure and the separate CSI2 demux bridge. Study note: `ISC` and `XISC` both force in the common base, so build/link expectations in the Makefile depend on these symbols being selected together.
