# Research: sources/bpf-next/tools/include/uapi/linux/bits.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/uapi/linux/bits.h`
- Purpose: defines generic bitmask-construction helpers.
- Important symbols: `__GENMASK`, `__GENMASK_ULL`, `__GENMASK_U128`.
- Dependencies: expects helper macros/types like `_UL`, `_ULL`, `_BIT128`, `__BITS_PER_LONG`, `__BITS_PER_LONG_LONG` from surrounding headers.
- Integration role: reused by low-level register and flag headers such as perf PMU definitions.
- Risks/study notes: this header intentionally assumes prerequisite macros are already available; included in isolation it is incomplete.
