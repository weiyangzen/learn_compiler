# Research: sources/bpf-next/drivers/media/platform/arm/mali-c55/Kconfig

Source group: `group-002181-d1225ccabe87`
Grouped report: `Docs/researches/groups/group-002181-d1225ccabe87_research.md`

## `sources/bpf-next/drivers/media/platform/arm/mali-c55/Kconfig`
Defines `CONFIG_VIDEO_MALI_C55` for the Arm Mali-C55 ISP driver. Important configuration points: architecture gating (`ARCH_VEXPRESS || ARCH_RENESAS || COMPILE_TEST`), dependency on `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, `OF`, and auto-selected media/vb2 support such as `MEDIA_CONTROLLER`, `V4L2_ISP`, `VIDEOBUF2_DMA_CONTIG`, and `VIDEOBUF2_VMALLOC`. Integration role is enabling the whole driver stack and its framework prerequisites. Study note: `V4L2_ISP` and the metadata queue selections signal this driver depends on the newer ISP parameter/statistics interfaces.
