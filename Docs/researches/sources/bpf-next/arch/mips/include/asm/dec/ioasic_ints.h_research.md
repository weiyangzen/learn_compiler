# Research: sources/bpf-next/arch/mips/include/asm/dec/ioasic_ints.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/dec/ioasic_ints.h`
- Purpose: bit positions and IRQ mapping helpers for I/O ASIC interrupt status/mask registers.
- Important symbols/config: `IO_INR_*` bit numbers, `IO_IRQ_BASE/LINES`, `IO_IRQ_NR/MASK`, split masks for low IRQs vs DMA IRQs.
- Dependencies/integration/risk: constant-only companion to `ioasic_addrs.h`. Same main risk: some high bits are wired differently on Maxine versus other DEC systems.
