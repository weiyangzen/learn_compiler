# Research: sources/bpf-next/drivers/media/platform/nxp/imx8-isi/Kconfig

Source group: `group-002193-b775997225d0`
Grouped report: `Docs/researches/groups/group-002193-b775997225d0_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx8-isi/Kconfig`

- Purpose: Kconfig entry for the i.MX8 ISI media driver and its optional mem2mem mode.
- Important symbols/configuration: `VIDEO_IMX8_ISI` is the main tristate; `VIDEO_IMX8_ISI_M2M` is an optional bool that enables mem2mem support and conditionally selects `V4L2_MEM2MEM_DEV`.
- Dependencies: `ARCH_MXC || COMPILE_TEST`, `HAS_DMA`, `PM`, and `VIDEO_DEV`; the driver also selects `MEDIA_CONTROLLER`, `V4L2_FWNODE`, `VIDEO_V4L2_SUBDEV_API`, and `VIDEOBUF2_DMA_CONTIG`.
- Integration role: establishes build-time feature gates that the C sources rely on, especially optional mem2mem registration/stub behavior.
- Risks: mem2mem support is hard-disabled unless the secondary symbol is set; PM is mandatory, so non-PM builds cannot include this driver.
- Study notes: the split between main driver and mem2mem mode is reflected directly in `imx8-isi-core.h` through `#ifdef CONFIG_VIDEO_IMX8_ISI_M2M` stubs.
