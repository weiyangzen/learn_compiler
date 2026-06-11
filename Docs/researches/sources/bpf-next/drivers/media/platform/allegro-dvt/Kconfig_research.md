# Research: sources/bpf-next/drivers/media/platform/allegro-dvt/Kconfig

Source group: `group-002178-e6c32a8b4adf`
Grouped report: `Docs/researches/groups/group-002178-e6c32a8b4adf_research.md`

## `sources/bpf-next/drivers/media/platform/allegro-dvt/Kconfig`
- Declares `CONFIG_VIDEO_ALLEGRO_DVT`, the Allegro DVT encoder driver option.
- Depends on mem2mem/video support and `ARCH_ZYNQMP || COMPILE_TEST`; selects `V4L2_MEM2MEM_DEV`, `VIDEOBUF2_DMA_CONTIG`, and `REGMAP_MMIO`.
- Help text identifies this as the Xilinx ZynqMP VCU encoder block and names the module `allegro`.
- Integration role: exposes the driver only in environments where V4L2 M2M and ZynqMP-style MMIO/regmap support exist.
