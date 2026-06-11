# Research: sources/bpf-next/include/trace/events/irq_matrix.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/irq_matrix.h`
- Purpose: traces allocation/reservation bookkeeping for the IRQ matrix allocator globally and per CPU.
- Important symbols: `irq_matrix_global`, `irq_matrix_global_update`, and `irq_matrix_cpu` classes instantiated for online/offline/reserve/assign/alloc/free operations.
- Dependencies/integration: tied to internal `struct irq_matrix` and `struct cpumap` fields. Risk/study note: these events are allocator-state snapshots; reconstructing causality requires event sequencing rather than any embedded action code.
