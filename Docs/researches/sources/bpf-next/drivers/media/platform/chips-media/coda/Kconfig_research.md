# Research: sources/bpf-next/drivers/media/platform/chips-media/coda/Kconfig

Source group: `group-002182-97a4394f1639`
Grouped report: `Docs/researches/groups/group-002182-97a4394f1639_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/coda/Kconfig`
- Defines `CONFIG_VIDEO_CODA`, a tristate for the Chips&Media Coda codec IP, and `CONFIG_VIDEO_IMX_VDOA`, a helper symbol default-enabled with Coda on i.MX6Q or `COMPILE_TEST`.
- Dependencies: `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, `OF`, and `(ARCH_MXC || COMPILE_TEST)`.
- Selects a codec-oriented stack: `SRAM`, `VIDEOBUF2_DMA_CONTIG`, `VIDEOBUF2_VMALLOC`, `V4L2_JPEG_HELPER`, `V4L2_MEM2MEM_DEV`, and `GENERIC_ALLOCATOR`.
- Integration role: build-time contract that Coda is a mem2mem codec, not a simple capture driver.
