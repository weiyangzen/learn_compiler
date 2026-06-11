# Research: sources/bpf-next/tools/lib/find_bit.c

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/find_bit.c`
- Purpose: generic bitmap scanning helpers copied into tools tree.
- Important symbols: macros `FIND_FIRST_BIT`, `FIND_NEXT_BIT`; exported fallback implementations `_find_first_bit`, `_find_first_and_bit`, `_find_first_zero_bit`, `_find_next_bit`, `_find_next_and_bit`, `_find_next_zero_bit`.
- Dependencies: kernel bitops/bitmap macros like `BITS_PER_LONG`, `BITMAP_FIRST_WORD_MASK`, `__ffs`, `min`, `unlikely`.
- Integration role: supplies common low-level bit-search primitives when architecture-specific overrides are absent.
- Risks/study notes: macro form is compact but subtle; callers rely on `size` being bit count, not byte count; final partial word handling is via `min(...)`, not explicit masking.
