# Research: sources/bpf-next/drivers/sh/intc/Makefile

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/sh/intc/Makefile`
- Purpose: build list for the SH INTC subsystem.
- Key symbols/config: always builds `access.o chip.o core.o handle.o irqdomain.o virq.o`; conditionally adds `balancing.o`, `userimask.o`, and `virq-debugfs.o`.
- Dependencies/integration: shows the subsystem split between register access, irq-chip behavior, registration, IRQ-domain support, and subgroup/VIRQ handling.
- Risks: none in logic.
- Study notes: this file mirrors the subsystem architecture cleanly.
