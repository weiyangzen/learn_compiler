# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/Kconfig

Source group: `group-002220-de733026503a`
Grouped report: `Docs/researches/groups/group-002220-de733026503a_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/Kconfig`
Purpose: Kconfig entry for the OMAP3 ISP camera driver.

Important symbols/configuration:
- `CONFIG_VIDEO_OMAP3` is tristate, gated by `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, `I2C`, OMAP3/IOMMU or `COMPILE_TEST`, `COMMON_CLK`, and `OF`.
- Selects `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `VIDEOBUF2_DMA_CONTIG`, `MFD_SYSCON`, and `V4L2_FWNODE`.
- `CONFIG_VIDEO_OMAP3_DEBUG` enables debug messages and is consumed in the Makefile via `-DDEBUG`.

Dependencies/integration:
- Confirms this driver is media-controller based and uses contiguous VB2 memory plus firmware-node endpoint parsing.

Risks:
- `ARM_DMA_USE_IOMMU` is selected only when `OMAP_IOMMU` is present; DMA/IOMMU behavior is configuration-sensitive.

Study notes:
- Read this before analyzing probe code in `isp.c`; it explains why OF, media graph, and DMA-contig assumptions exist.
