# Research: sources/bpf-next/drivers/media/platform/atmel/Kconfig

Source group: `group-002182-97a4394f1639`
Grouped report: `Docs/researches/groups/group-002182-97a4394f1639_research.md`

## `sources/bpf-next/drivers/media/platform/atmel/Kconfig`
- Defines `CONFIG_VIDEO_ATMEL_ISI`, a tristate V4L2 platform capture driver for Atmel ISI.
- Build dependencies: `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, `OF`, and `ARCH_AT91 || COMPILE_TEST`.
- Selects `VIDEOBUF2_DMA_CONTIG` and `V4L2_FWNODE`, signaling a DMA-contig vb2 capture path with DT/fwnode graph discovery.
- Integration role: the Kconfig gate for `atmel-isi.o`.
