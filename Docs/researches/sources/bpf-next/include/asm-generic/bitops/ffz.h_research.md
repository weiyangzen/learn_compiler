# Research: sources/bpf-next/include/asm-generic/bitops/ffz.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/bitops/ffz.h`
- Purpose: helper to find the first zero bit in a word.
- Important symbols: `#define ffz(x) __ffs(~(x))`.
- Dependencies/integration: depends entirely on the chosen `__ffs` backend.
- Risks/study notes: undefined if no zero exists, so callers must ensure the word is not all ones.
