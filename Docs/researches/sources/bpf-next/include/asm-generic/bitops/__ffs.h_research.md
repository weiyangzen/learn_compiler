# Research: sources/bpf-next/include/asm-generic/bitops/__ffs.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/bitops/__ffs.h`
- Purpose: portable implementation of “find first set bit” index in an unsigned long.
- Important symbols: `generic___ffs()` and default `#define __ffs(word) generic___ffs(word)`.
- Dependencies/integration: depends on `BITS_PER_LONG`; architectures can override via `__HAVE_ARCH___FFS`.
- Risks/study notes: undefined for zero input, so callers must precheck. The implementation is branchy but simple and width-aware.
