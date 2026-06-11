# Research: sources/bpf-next/include/linux/spinlock_types_raw.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/spinlock_types_raw.h`
- Purpose / key symbols / deps: defines `raw_spinlock_t` as `arch_spinlock_t` plus optional debug owner/magic metadata and optional lockdep map. Supplies `SPINLOCK_MAGIC`, debug/dep-map initializer macros, and `DEFINE_RAW_SPINLOCK`.
- Integration / risks / study notes: this is the stable raw-lock substrate beneath generic spinlocks and lock guards. Risks are configuration-sensitive size/layout changes and the fact that raw locks retain true raw semantics even on RT, so callers must use them only where sleeping/spinlock substitution is unacceptable.
