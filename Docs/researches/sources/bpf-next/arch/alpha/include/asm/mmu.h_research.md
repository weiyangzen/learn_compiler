# Research: sources/bpf-next/arch/alpha/include/asm/mmu.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/mmu.h`
Purpose: defines Alpha MMU context storage type. Key symbols: `mm_context_t` as `unsigned long[NR_CPUS]`. Role: per-mm per-CPU ASN/version tracking storage used by `mmu_context.h`. Risks/study: ties context representation directly to CPU count.
