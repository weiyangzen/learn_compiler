# Research: sources/bpf-next/arch/mips/include/asm/local.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/local.h`
MIPS implementation of `local_t` built on `atomic_long_t`. It provides the usual local counter API plus LL/SC-backed `local_add_return()` and `local_sub_return()`, cmpxchg helpers, and raw per-CPU-style macros such as `__local_inc`. Dependencies include atomics, cmpxchg, compiler/asm helpers, interrupt save/restore, and the `kernel_uses_llsc` runtime capability; integration-wise it is the arch implementation behind local reference/counter patterns. Risks/study notes: the fast paths are LL/SC vs IRQ-disabled fallbacks, and `__local_dec(l)` expands to increment rather than decrement, which is a visible macro-level hazard to verify.
