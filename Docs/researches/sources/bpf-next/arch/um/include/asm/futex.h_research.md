# Research: sources/bpf-next/arch/um/include/asm/futex.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/futex.h`
- Purpose: UML futex arch API declarations.
- Important symbols: `arch_futex_atomic_op_inuser()`, `futex_atomic_cmpxchg_inatomic()`.
- Dependencies/integration: included by generic futex code.
- Risks/study notes: implementation is elsewhere; this header only establishes the required arch hooks.
