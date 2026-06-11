# Research: sources/bpf-next/include/asm-generic/bitops/ffs.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/bitops/ffs.h`
- Purpose: generic portable implementation of `ffs`.
- Important symbols: `generic_ffs(int x)` and default `#define ffs(x) generic_ffs(x)`.
- Dependencies/integration: overrideable by architectures or builtin headers.
- Risks/study notes: returns 1-based positions and 0 for zero, matching libc semantics rather than `__ffs`.
