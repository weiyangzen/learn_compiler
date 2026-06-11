# Research: sources/bpf-next/include/asm-generic/bitops.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/bitops.h`
- Purpose: aggregation header for generic bit-operations building blocks.
- Important symbols: includes scan helpers (`__ffs`, `ffz`, `fls`, `__fls`, `fls64`), scheduling/hweight/lock helpers, atomic and non-atomic bitops, endian helpers, and ext2 helpers.
- Dependencies/integration: only valid through `<linux/bitops.h>`; enforces that with a preprocessor error.
- Risks/study notes: it is a composition point, so the key study task is understanding which subheaders an architecture overrides versus inherits.
