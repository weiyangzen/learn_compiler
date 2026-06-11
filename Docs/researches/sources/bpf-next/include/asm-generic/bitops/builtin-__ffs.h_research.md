# Research: sources/bpf-next/include/asm-generic/bitops/builtin-__ffs.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/bitops/builtin-__ffs.h`
- Purpose: compiler-builtin implementation of `__ffs`.
- Important symbols: `__ffs(unsigned long word)` using `__builtin_ctzl`.
- Dependencies/integration: alternative to the generic manual scan on compilers that support builtins.
- Risks/study notes: still undefined on zero. Useful mainly for performance/codegen comparison.
