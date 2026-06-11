# Research: sources/bpf-next/drivers/media/platform/renesas/rcar-vin/Kconfig

Source group: `group-002202-7d4f2e6b5ce8`
Grouped report: `Docs/researches/groups/group-002202-7d4f2e6b5ce8_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rcar-vin/Kconfig`
- Purpose: build-time option for the Renesas VIN capture driver.
- Important configuration: `CONFIG_VIDEO_RCAR_VIN` is tristate, depends on platform V4L2/media-controller support and OF, and selects `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `VIDEOBUF2_DMA_CONTIG`, and `V4L2_FWNODE`.
- Integration role: enables module `rcar-vin`, the capture node for R-Car Gen2/Gen3 and RZ/G families.
- Risks: none in-file; the selected VB2 backend already signals DMA-contiguous capture design.
- Study notes: the dependency/select set matches what is used in `rcar-core.c`, `rcar-dma.c`, and `rcar-v4l2.c`.
