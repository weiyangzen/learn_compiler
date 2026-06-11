# Research: sources/bpf-next/arch/powerpc/include/asm/mmu.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/mmu.h`
Primary PowerPC MMU capability and page-size taxonomy header. It defines the `MMU_FTR_*` feature bitset, per-CPU default/possible/always feature composition, jump-label-accelerated `mmu_has_feature()`, radix/hash helpers, strict RWX helpers, page-size indices, and various init/cleanup declarations. Dependencies span CPU tables, page definitions, jump labels, and subarch MMU headers; integration role is the central feature-discovery ABI for PPC MMU code. Risk/study note: feature bits are used in both C and asm fixups, so reassigning them or altering `MMU_FTRS_POSSIBLE/ALWAYS` has broad fallout.
