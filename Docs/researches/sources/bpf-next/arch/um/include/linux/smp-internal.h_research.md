# Research: sources/bpf-next/arch/um/include/linux/smp-internal.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/linux/smp-internal.h`
- Purpose: internal UML SMP declarations.
- Important symbols: `prefill_possible_map()` and `cpu_irqstacks[NR_CPUS][THREAD_SIZE]`.
- Dependencies/integration: used by UML SMP core.
- Risks/study notes: on non-SMP builds `prefill_possible_map()` is a no-op inline.
