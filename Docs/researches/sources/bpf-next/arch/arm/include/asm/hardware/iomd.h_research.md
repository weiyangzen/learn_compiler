# Research: sources/bpf-next/arch/arm/include/asm/hardware/iomd.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/hardware/iomd.h`
Purpose: register map for the Acorn/CLPS7500 IOMD ASIC. Important content is raw read/write macros, many controller/timer/ROM/DRAM/DMA/video registers, DMA control/status bits, and `video_set_dma()` helper using `SCREEN_START`. Integration role is legacy machine support for interrupts, DMA, display, and memory timing. Risks/study: some registers are `CONFIG_ARCH_RPC`-only, so platform coverage is fragmented.
