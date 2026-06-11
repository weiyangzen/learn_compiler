# Research: sources/bpf-next/arch/mips/include/asm/sync.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/sync.h`
- Defines assembler/preprocessor machinery for emitting MIPS `sync` instructions with architecture- and bug-specific variants for completion/order barriers.
- Key symbols: `__SYNC_full/rmb/wmb/giniv`, reason flags like `__SYNC_weak_ordering`, Loongson and Octeon workaround selectors, and `__SYNC()/__SYNC_ELSE()`; assembly emission is gated by `CONFIG_CPU_HAS_SYNC`.
- Risk/study note: semantics are intentionally conservative today (`full` for most cases); barrier weakening here would affect memory-model correctness across atomic, SMP, and icache/TLB invalidation code.
