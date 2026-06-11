# Research: sources/bpf-next/drivers/media/platform/ti/am437x/am437x-vpfe_regs.h

Source group: `group-002218-53ab060c0199`
Grouped report: `Docs/researches/groups/group-002218-53ab060c0199_research.md`

## `sources/bpf-next/drivers/media/platform/ti/am437x/am437x-vpfe_regs.h`
Register offsets and bit definitions for the AM437x VPFE/CCDC block. This is the hardware programming reference consumed by the main driver for timing, buffer addressing, sync polarity, interrupt enable/clear, and packing/alignment behavior. Integration role is ABI-like: any bug in these constants propagates directly into capture timing and DMA setup.
