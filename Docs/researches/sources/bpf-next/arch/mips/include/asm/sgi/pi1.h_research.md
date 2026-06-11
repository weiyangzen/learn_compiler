# Research: sources/bpf-next/arch/mips/include/asm/sgi/pi1.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/sgi/pi1.h`
- Purpose: register layout and control bits for the SGI PI1 parallel-port block.
- Key symbols: `struct pi1_regs` and control/status/DMA/timer bit definitions such as `PI1_CTRL_*`, `PI1_DMACTRL_*`, `PI1_INTMASK_*`.
- Dependencies/integration/risk: used by SGI IOC/parallel-port support. Risk is low but hardware-facing; mode bits encode multiple printer protocols and DMA directions.
