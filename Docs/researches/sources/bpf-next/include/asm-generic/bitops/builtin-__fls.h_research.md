# Research: sources/bpf-next/include/asm-generic/bitops/builtin-__fls.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/bitops/builtin-__fls.h`
- Purpose: compiler-builtin implementation of `__fls`.
- Important symbols: `__fls(unsigned long word)` using `__builtin_clzl`.
- Dependencies/integration: alternative backend for most-significant-set-bit lookup.
- Risks/study notes: undefined on zero for the same reason as the manual version.
