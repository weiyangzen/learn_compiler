# Research: sources/bpf-next/arch/sparc/include/asm/irq_64.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/irq_64.h`
- Purpose: sparc64 interrupt controller constants and core interrupt-building APIs.
- Key symbols/config: IMAP/ICLR register fields, `NR_IRQS 2048`, builders like `build_irq()`, `sun4v_build_irq()`, MSI helpers, allocator/free APIs, softint accessors, and per-CPU hardirq/softirq stack externs.
- Dependencies/integration: central to mapping firmware/hypervisor interrupt IDs into Linux IRQs on sun4u/sun4v.
- Risks/study notes: interrupt identity is built from hardware register fragments (`IGN`, `INO`, target IDs), so bad field interpretation causes wrong IRQ routing; MSI build/destroy calls are split by platform family.
