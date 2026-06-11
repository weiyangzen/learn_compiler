# Research: sources/bpf-next/arch/sparc/include/asm/cpudata_32.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/cpudata_32.h`
Purpose: SPARC32 per-CPU data layout. Important symbols: `cpuinfo_sparc` fields `udelay_val`, `clock_tick`, `counter`, SMP irq counters, `prom_node`, `mid`, `next`; per-CPU declaration helpers. Dependencies: percpu API. Integration role: timing and topology state for SPARC32. Risks/study notes: structure mixes hot timing fields and topology metadata without explicit cacheline separation.
