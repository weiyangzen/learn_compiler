# Research: sources/bpf-next/arch/arm64/include/asm/cputype.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/cputype.h`
Purpose: CPU identification constants and helpers for MIDR/MPIDR decoding and model matching. Key symbols: MPIDR affinity macros, MIDR field extractors, large implementor/part-number tables, `midr_range`, `MIDR_RANGE`, `midr_is_cpu_model_range()`, `read_cpuid_*`. Depends on sysreg access and architecture register formats; integrates with errata matching, feature quirks, and topology/cache identity logic. Risks/study: this is effectively an arm64 CPU model database, so new cores extend it frequently.
