# Research: sources/bpf-next/arch/m68k/include/asm/atari_stdma.h

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/atari_stdma.h`
- Declares the ST-DMA arbitration/locking API (`stdma_try_lock`, `stdma_lock`, `stdma_release`, etc.) for Atari shared DMA hardware.
- Integration role is coordination between drivers sharing the Atari DMA engine. The key design point is that ownership is expressed by `irq_handler_t` plus opaque data, not by device structs.
