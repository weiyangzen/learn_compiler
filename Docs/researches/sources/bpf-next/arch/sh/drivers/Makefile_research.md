# Research: sources/bpf-next/arch/sh/drivers/Makefile

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/Makefile`
Purpose: SH driver build aggregation. Key config: always builds `dma/` and `platform_early.o`; conditionally adds PCI, push-switch, and heartbeat drivers. Integration role: maps Kconfig selections to object lists.
