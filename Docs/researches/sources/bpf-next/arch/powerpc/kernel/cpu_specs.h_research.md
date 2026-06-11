# Research: sources/bpf-next/arch/powerpc/kernel/cpu_specs.h

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/cpu_specs.h`
- Purpose: dispatcher header selecting one architecture-specific `cpu_specs[]` table at compile time.
- Important symbols/config: conditional includes for `cpu_specs_{47x,44x,8xx,85xx,e500mc,book3s_32,book3s_64}.h`.
- Dependencies: Kconfig architecture family selection.
- Integration role: included by `cputable.c` to provide the concrete `cpu_specs[]` array used for PVR matching.
- Risks/study notes: exactly one relevant table definition must survive preprocessing; wrong config combinations would create missing or conflicting `cpu_specs[]` definitions.
