# Research: sources/bpf-next/arch/x86/include/asm/atomic.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/atomic.h`
- Purpose: x86 implementation of 32-bit `atomic_t` primitives.
- Important symbols: `arch_atomic_read/set`, arithmetic ops, test-return forms (`arch_atomic_dec_and_test`), fetch ops, bitwise ops, cmpxchg/xchg wrappers; includes either `atomic64_32.h` or `atomic64_64.h`.
- Dependencies/integration: built on `LOCK_PREFIX`, `xadd`, `arch_cmpxchg`, and `GEN_*_RMWcc` condition-code helpers.
- Risks/study notes: some ops use direct locked ALU instructions while fetch-and/or/xor use cmpxchg loops; memory ordering is x86-native plus explicit `memory` clobbers, not separate barrier primitives here.
