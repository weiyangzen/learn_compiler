# Research: sources/bpf-next/arch/mips/include/asm/futex.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/futex.h`
- Purpose: MIPS futex atomic user-memory operations using LL/SC with user-access fixups, plus fallback local implementations.
- Important symbols/config: `arch_futex_atomic_op_inuser`, `futex_atomic_cmpxchg_inatomic`, and large `__futex_atomic_op` macro with special handling for `CONFIG_WAR_R10000_LLSC` and `cpu_has_llsc`.
- Dependencies/integration/risk: depends on user access macros, sync/barrier helpers, `cpu_has_llsc`, and ex-table fixups. High-risk concurrency path: correctness hinges on precise LL/SC, memory barriers, and fault fixup sequences; non-LLSC fallback is explicitly “non-SMP”.
