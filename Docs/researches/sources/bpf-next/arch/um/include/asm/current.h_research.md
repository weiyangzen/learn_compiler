# Research: sources/bpf-next/arch/um/include/asm/current.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/current.h`
- Purpose: defines `current` for UML.
- Important symbols: `cpu_tasks[]`, `get_current()`, `current`.
- Dependencies/integration: uses `uml_curr_cpu()` from shared SMP support.
- Risks/study notes: current task lookup is per-CPU array based, so scheduler/SMP code must keep `cpu_tasks[]` accurate.
