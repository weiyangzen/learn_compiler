# Research: sources/bpf-next/drivers/media/platform/st/sti/bdisp/Kconfig

Source group: `group-002214-ba4448a030d1`
Grouped report: `Docs/researches/groups/group-002214-ba4448a030d1_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/bdisp/Kconfig`
Defines `CONFIG_VIDEO_STI_BDISP`, a tristate mem2mem V4L2 driver option for the STMicroelectronics BDISP 2D blitter. Dependencies are `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, and `ARCH_STI || COMPILE_TEST`; it selects `VIDEOBUF2_DMA_CONTIG` and `V4L2_MEM2MEM_DEV`. Integration role is straightforward kernel config gating for the BDISP driver.
