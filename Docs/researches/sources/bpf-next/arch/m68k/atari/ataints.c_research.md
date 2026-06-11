# Research: sources/bpf-next/arch/m68k/atari/ataints.c

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/atari/ataints.c`
- Purpose: Atari interrupt-controller setup for autovector, MFP, Timer D fan-out, and EtherNAT CPLD interrupts.
- Important symbols: `atari_irq_chip`, `atari_mfptimer_chip`, `atari_ethernat_chip`, `atari_init_IRQ()`, `atari_register_vme_int()`, and `atari_unregister_vme_int()`.
- Dependencies: Atari hardware presence checks, MFP/SCC/SCU/ST-DMA helpers, vector table access, and EtherNAT MMIO via `ioremap`.
- Integration role: central IRQ demux/controller install for Atari machines, including user interrupt vectors and special-case timer D and external adapter IRQs.
- Risks/study notes: EtherNAT CPLD register mapping is lazy and repeated in enable/disable/startup paths. VME vector allocator scans a bitmap but only checks `i == 16`, despite the bitmap/comment implying 32 possible entries; that limit deserves scrutiny.
