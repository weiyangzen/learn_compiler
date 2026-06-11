# Research: sources/bpf-next/drivers/sh/intc/Kconfig

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/sh/intc/Kconfig`
- Purpose: configuration options for the SH interrupt-controller subsystem.
- Key symbols/config: `SH_INTC` selects `IRQ_DOMAIN`; optional features are `INTC_USERIMASK`, `INTC_BALANCING`, and `INTC_MAPPING_DEBUG`.
- Dependencies/integration: feature gating directly matches optional source files in `drivers/sh/intc/Makefile`.
- Risks: feature availability is architecture-specific (`CPU_SH4A`, `CPU_SHX3`, `DEBUG_FS`, SMP).
- Study notes: read this before the source files to understand why `userimask`, `balancing`, and debugfs code may be absent.
