# Research: sources/bpf-next/arch/loongarch/include/asm/atomic-amo.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/atomic-amo.h`
Implements `arch_atomic_*` and `arch_atomic64_*` using LoongArch AMO instructions when `CONFIG_CPU_HAS_AMO` is enabled. Macro families generate add/sub/and/or/xor plus fetch/return variants, with `_db` suffixed AMOs providing ordered forms and relaxed aliases exposed through `#define` renames. This is the fast-path atomic backend; the main study point is memory-order mapping, and the main risk is assuming all aliases differ semantically when several acquire/release names map to the same implementation.
