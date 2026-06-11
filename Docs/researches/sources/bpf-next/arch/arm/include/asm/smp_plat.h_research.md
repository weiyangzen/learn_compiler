# Research: sources/bpf-next/arch/arm/include/asm/smp_plat.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/smp_plat.h`
Purpose: ARM SMP/platform utility helpers around topology, CPUID, broadcast requirements, and logical CPU mapping. Key symbols/config: `is_smp()`, `smp_cpuid_part()`, `tlb_ops_need_broadcast()`, `cache_ops_need_broadcast()`, `cpu_logical_map()`, `get_logical_index()`, `struct mpidr_hash`, and platform capability probes. Dependencies/integration: used by MM/cache, boot, and scheduler topology code. Risks/study notes: broadcast requirements come from CPUID MMFR3 fields; `mpidr_hash` layout is consumed by assembly sleep code.
