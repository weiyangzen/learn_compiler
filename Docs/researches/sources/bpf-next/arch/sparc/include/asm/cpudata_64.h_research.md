# Research: sources/bpf-next/arch/sparc/include/asm/cpudata_64.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/cpudata_64.h`
Purpose: SPARC64 per-CPU data layout. Important symbols: `cpuinfo_sparc` with `__softirq_pending`, `__nmi_count`, cache sizes/line sizes, package/core/proc IDs; per-CPU helpers. Dependencies: `trap_block.h` after non-assembler section. Integration role: core per-CPU state, including `__softirq_pending` placement relied on by trap code. Risks/study notes: comment “must be 1st” for `__softirq_pending` makes layout ABI-critical for assembly.
