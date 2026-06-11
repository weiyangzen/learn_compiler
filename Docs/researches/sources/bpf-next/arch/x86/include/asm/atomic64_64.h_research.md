# Research: sources/bpf-next/arch/x86/include/asm/atomic64_64.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/atomic64_64.h`
- Purpose: native 64-bit x86 implementation of `atomic64_t` operations.
- Important symbols: `arch_atomic64_read/set/add/sub/inc/dec`, condition-return variants, `arch_atomic64_add_return`, `arch_atomic64_fetch_add`, `arch_atomic64_cmpxchg/try_cmpxchg/xchg`, bitwise ops and fetch loops.
- Dependencies/integration: uses `LOCK_PREFIX`, `xadd`, generic cmpxchg helpers, and `GEN_*_RMWcc`.
- Risks/study notes: much simpler than the 32-bit variant because 64-bit locked instructions exist; fetch-and/or/xor still use cmpxchg loops rather than specialized return-value instructions.
