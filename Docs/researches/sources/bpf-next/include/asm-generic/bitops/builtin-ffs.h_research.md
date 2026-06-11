# Research: sources/bpf-next/include/asm-generic/bitops/builtin-ffs.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/bitops/builtin-ffs.h`
- Purpose: macro-based builtin `ffs`.
- Important symbols: `#define ffs(x) __builtin_ffs(x)`.
- Dependencies/integration: mirrors libc/compiler `ffs` semantics where return values are 1-based and zero means no bits set.
- Risks/study notes: unlike `__ffs`, this one is defined on zero by returning 0.
