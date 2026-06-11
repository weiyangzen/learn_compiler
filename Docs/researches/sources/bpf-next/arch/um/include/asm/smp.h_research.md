# Research: sources/bpf-next/arch/um/include/asm/smp.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/smp.h`
- Purpose: SMP-specific UML arch hooks.
- Important symbols: `raw_smp_processor_id()`, IPI send function prototypes.
- Dependencies/integration: enabled only under `CONFIG_SMP`; relies on shared `uml_curr_cpu()`.
- Risks/study notes: absent entirely on non-SMP builds.
