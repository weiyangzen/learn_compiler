# Research: sources/bpf-next/arch/arc/include/asm/atomic64-arcv2.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/atomic64-arcv2.h`
ARCv2-specific 64-bit atomics using `llockd`/`scondd`, plus 64-bit cmpxchg/xchg/dec-if-positive/fetch-add-unless. Important assumptions: `atomic64_t.counter` is `__aligned(8)` and slab alignment may be raised elsewhere to satisfy that. Dependencies include ARCv2 LL64+LLSC support and memory barriers from `barrier.h`. Risks: alignment is critical, ordering is partly provided by explicit `smp_mb()`, and inline asm uses paired low/high-word ops that are easy to misread.
