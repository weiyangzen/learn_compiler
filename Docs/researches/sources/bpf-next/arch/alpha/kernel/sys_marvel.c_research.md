# Research: sources/bpf-next/arch/alpha/kernel/sys_marvel.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/sys_marvel.c`
- Marvel/IO7 platform code: IRQ-controller setup for IO7 LSIs/MSIs, PCI IRQ/MSI mapping, error-routing setup, and local-PE interrupt redirection for SMP.
- Important symbols: `io7_device_interrupt`, `io7_get_irq_ctl`, `io7_enable_irq`, `init_io7_irqs`, `marvel_init_irq`, `marvel_map_irq`, `marvel_smp_callin`, vector `marvel_ev7_mv`.
- Dependencies/integration: depends on Marvel topology helpers (`marvel_find_io7`, `marvel_next_io7`), IO7 CSRs, PCI MSI capability parsing, error-handler registration, and EV7-specific MMU/IO macros.
- Risks/study notes: IRQ number space encodes both legacy/MSI vector and processing element (`PE`) ID; code directly parses MSI config space and logs MSI usage; SMP startup actively retargets local IO7 interrupts to the CPU at the same PE, so boot-time routing and post-callin routing differ.
