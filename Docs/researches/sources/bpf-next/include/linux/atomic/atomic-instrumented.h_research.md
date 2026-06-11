# Research: sources/bpf-next/include/linux/atomic/atomic-instrumented.h

Source group: `group-003743-280c4fcde8de`
Grouped report: `Docs/researches/groups/group-003743-280c4fcde8de_research.md`

## `sources/bpf-next/include/linux/atomic/atomic-instrumented.h`
- Purpose: generated wrapper layer that exposes the public `atomic_*`, `atomic64_*`, `atomic_long_*`, `xchg*`, `cmpxchg*`, and `try_cmpxchg*` APIs with explicit sanitizer/concurrency instrumentation before delegating to corresponding `raw_*` primitives.
- Important symbols/config: includes `<linux/build_bug.h>`, `<linux/compiler.h>`, and `<linux/instrumented.h>`; every wrapper is `static __always_inline`; ordering variants are encoded by naming (`_acquire`, `_release`, `_relaxed`) and by extra KCSAN hooks such as `kcsan_mb()` and `kcsan_release()`.
- Dependencies: assumes `atomic_t`, `atomic64_t`, `atomic_long_t`, `raw_atomic*`, `raw_atomic64*`, `raw_atomic_long*`, `raw_xchg*`, `raw_cmpxchg*`, and instrumentation helpers like `instrument_atomic_read_write()` exist elsewhere; this header is glue, not an implementation of atomic instructions.
- Integration role: centralizes the rule “instrumented by default, raw only for `noinstr`/instrumentation-unsafe paths,” so generic kernel code gets KASAN/KCSAN visibility without changing call sites.
- Risks/study notes: very repetitive generated code means correctness depends on the generator script, not hand review; the contract difference between public `atomic_*` and `raw_atomic_*` is critical; `try_cmpxchg*` additionally instruments the caller-provided `old` pointer, which matters for race/debug visibility.
