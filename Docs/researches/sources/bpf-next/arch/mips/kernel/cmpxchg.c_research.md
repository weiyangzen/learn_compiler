# Research: sources/bpf-next/arch/mips/kernel/cmpxchg.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/cmpxchg.c`
- Purpose: implements sub-word exchange/compare-exchange by looping over aligned 32-bit `arch_cmpxchg`.
- Important symbols: `__xchg_small`, `__cmpxchg_small`.
- Dependencies/integration: relies on `arch_cmpxchg`, `GENMASK`, endianness-sensitive shift calculation, and natural alignment assumptions.
- Risks/study notes: sub-word atomics are synthesized, not native; misalignment is only warned, not prevented, so callers must obey alignment contracts.
