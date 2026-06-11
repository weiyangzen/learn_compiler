# Research: sources/bpf-next/arch/powerpc/include/asm/futex.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/futex.h`
- Purpose: PowerPC futex atomic operation implementations against user memory.
- Important symbols: `__futex_atomic_op` inline asm template; `arch_futex_atomic_op_inuser()` supporting `SET/ADD/OR/ANDN/XOR`; `futex_atomic_cmpxchg_inatomic()`.
- Dependencies/integration: depends on `masked_user_access_begin()`, `user_access_end()`, exception tables, PowerPC reservation instructions `lwarx/stwcx.`, and atomic barrier macros from `asm/synch.h`.
- Risks/study notes: only 32-bit word futex operations are defined here. Fault handling is encoded via fixup sections returning `-EFAULT`; unsupported ops return `-ENOSYS`.
