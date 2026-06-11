# Research: sources/bpf-next/arch/sparc/kernel/asm-offsets.c

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/kernel/asm-offsets.c`
Purpose: generate assembly-visible structure offsets at build time. Important symbols: `DEFINE`/`OFFSET` emissions for `task_struct.thread`, `mm_struct.context`, `vm_area_struct.vm_mm`, and hibernation `saved_context` fields on SPARC64. Integration/risk/study: assembly entry/suspend code depends on these generated constants; config guards show only a small subset is needed here.
