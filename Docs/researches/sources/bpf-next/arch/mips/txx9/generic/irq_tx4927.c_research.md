# Research: sources/bpf-next/arch/mips/txx9/generic/irq_tx4927.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/txx9/generic/irq_tx4927.c`
- Purpose/integration: initializes TX4927 interrupt controller and raises priority of key classes.
- Key symbols/deps: `mips_cpu_irq_init()`, `txx9_irq_init()`, chained handler on `MIPS_CPU_IRQ_BASE + TX4927_IRC_INT`, and priority boosts for ECC/WTO/PCI errors, timers, and SIO.
- Study notes: the chained IRQ model means the CPU sees one cascade and `txx9_irq()` handles the second level.
