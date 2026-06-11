# Research: sources/bpf-next/arch/arc/include/asm/atomic-llsc.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/atomic-llsc.h`
LL/SC-backed 32-bit atomic operations for ARC. Macro families generate arithmetic/bitwise ops, `_return_relaxed`, and `fetch_*_relaxed` variants using `llock`/`scond` retry loops over `atomic_t->counter`. Dependencies are `CONFIG_ARC_HAS_LLSC` and the generic atomic API naming contract. Risk: all semantics are relaxed-only here, so ordering must come from generic wrappers/barriers.
