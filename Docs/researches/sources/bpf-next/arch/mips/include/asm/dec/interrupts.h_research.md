# Research: sources/bpf-next/arch/mips/include/asm/dec/interrupts.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/dec/interrupts.h`
- Purpose: shared DEC interrupt numbering and dispatch table declarations.
- Important symbols/config: flat `DEC_IRQ_*` numbering for onboard devices and ASIC DMA events, CPU IRQ bit helpers (`DEC_CPU_IRQ_NR/MASK`), table externs `dec_interrupt`, `cpu_mask_nr_tbl`, `asic_mask_nr_tbl`, and machine-specific interrupt entrypoints.
- Dependencies/integration/risk: depends on generic `irq.h` and `asm/mipsregs.h`; used to unify very different DEC interrupt topologies behind common numbering. Risk comes from fixed table sizes (`DEC_MAX_CPU_INTS`, `DEC_MAX_ASIC_INTS`) and mixed status-vs-IRQ meanings on some machines.
