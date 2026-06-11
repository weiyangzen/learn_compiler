# Research: sources/bpf-next/include/linux/count_zeros.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/count_zeros.h`
Purpose: generic leading/trailing zero count helpers over `unsigned long`.

- Important symbols: `count_leading_zeros()` using `fls`/`fls64`, and `count_trailing_zeros()` using `__ffs`.
- Dependencies: arch bitops.
- Integration role: uniform helpers for callers that want semantic names and defined zero-input behavior.
- Risks: relies on `sizeof(unsigned long)` dispatch for CLZ and on `__ffs` being valid only for nonzero input, hence explicit zero guard in CTZ.
- Study notes: the zero case is part of the documented contract: both return `BITS_PER_LONG` when input is zero.
