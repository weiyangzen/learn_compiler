# Research: sources/bpf-next/arch/arm/include/asm/hardware/memc.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/hardware/memc.h`
Purpose: simple video-DMA programming interface for MEMC-based systems. It defines VDMA register numbers/constants, `memc_write()`, and `video_set_dma()`. Integration role is legacy framebuffer/display support. Risk/study: helper assumes word-shifted register encoding.
