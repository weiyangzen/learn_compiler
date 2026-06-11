# Research: sources/bpf-next/arch/arm64/include/asm/futex.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/futex.h`
Purpose: futex atomic operations on user memory using LL/SC or LSUI when available. Key symbols: `__llsc_futex_atomic_*`, `__lsui_futex_atomic_*`, `__lsui_cmpxchg32/64`, `arch_futex_atomic_op_inuser()`, `futex_atomic_cmpxchg_inatomic()`. Depends on uaccess enabling/masking, LSUI feature plumbing, extable uaccess fixups, and futex op definitions; integrates with futex syscall internals. Risks/study: retry/error behavior is subtle (`-EAGAIN` used for contention/limit paths), and LSUI 32-bit cmpxchg emulates through a containing 64-bit CAS with alignment assumptions.
