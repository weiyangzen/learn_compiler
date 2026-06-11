# Research: sources/bpf-next/drivers/media/platform/st/stm32/Kconfig

Source group: `group-002216-76e4cbfd1847`
Grouped report: `Docs/researches/groups/group-002216-76e4cbfd1847_research.md`

## `sources/bpf-next/drivers/media/platform/st/stm32/Kconfig`
- Purpose: build-time configuration for STM32 media platform drivers in this subtree.
- Important symbols/configuration: `VIDEO_STM32_CSI`, `VIDEO_STM32_DCMI`, `VIDEO_STM32_DCMIPP`, and `VIDEO_STM32_DMA2D` are separate tristates. Dependencies distinguish platform capture drivers from mem2mem (`V4L_PLATFORM_DRIVERS` vs `V4L_MEM2MEM_DRIVERS`).
- Dependencies: selects required framework pieces such as `MEDIA_CONTROLLER`, `V4L2_FWNODE`, `VIDEOBUF2_DMA_CONTIG`, `VIDEO_V4L2_SUBDEV_API`, and `V4L2_MEM2MEM_DEV`.
- Integration role: determines which objects the Makefiles below compile and which framework helpers are guaranteed available.
- Risks: missing selects would break runtime assumptions in the source, especially vb2 DMA-contig and mem2mem helpers. `COMPILE_TEST` broadens build coverage but not runtime validation.
- Study notes: DCMIPP and CSI are newer media-controller/subdev style pieces; DMA2D is mem2mem; DCMI is classic capture with async-subdev graphing.
