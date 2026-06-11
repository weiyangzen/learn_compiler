# Research: sources/bpf-next/include/asm-generic/atomic.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/atomic.h`
- Purpose: generic C implementation of 32-bit atomic ops, built either from `arch_cmpxchg()` on SMP or from IRQ-disable critical sections on UP.
- Important symbols: macro-generated `generic_atomic_*` operations for add/sub/and/or/xor, fetch variants, and aliases to `arch_atomic_*`; `arch_atomic_read/set` use `READ_ONCE`/`WRITE_ONCE`.
- Dependencies/integration: depends on `asm/cmpxchg.h`, `asm/barrier.h`, and `linux/irqflags.h` in the UP path. It provides the architecture backend when no custom atomic implementation exists.
- Risks/study notes: correctness depends on `arch_cmpxchg()` semantics on SMP. The UP fallback is only atomic with respect to local IRQ concurrency, which is appropriate for true UP but not a substitute for SMP support.
