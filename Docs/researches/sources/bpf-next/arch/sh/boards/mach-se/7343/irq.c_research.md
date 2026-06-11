# Research: sources/bpf-next/arch/sh/boards/mach-se/7343/irq.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-se/7343/irq.c`
Purpose: CPLD-backed IRQ-domain implementation for SE7343. Important symbols: remapped `se7343_irq_regs`, linear `se7343_irq_domain`, chained demux `se7343_irq_demux()`, domain creation, generic-chip setup, and binding of FPGA sources behind CPU `IRQ0/1/4/5`. Dependencies/integration: `setup.c` later uses `irq_find_mapping()` against `se7343_irq_domain` to wire UART and USB IRQ resources dynamically. Risks/study: if domain creation fails, later device IRQ population also fails implicitly; this is a modernized design compared with older board files.
