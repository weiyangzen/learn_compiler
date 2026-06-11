# Research: sources/bpf-next/arch/arc/include/asm/dma.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/dma.h`
Defines `MAX_DMA_ADDRESS` as `0xC0000000`. Integration role is DMA zone/address-limit policy and is used by memory init. Very small but ABI-significant for low-memory assumptions.
