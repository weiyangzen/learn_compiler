# Research: sources/bpf-next/lib/find_bit.c

Source group: `group-003969-4b80db46995d`
Grouped report: `Docs/researches/groups/group-003969-4b80db46995d_research.md`

## `sources/bpf-next/lib/find_bit.c`
- Purpose: generic bitmap-search implementation for architectures that do not supply specialized versions, plus composite helpers (`and`, `andnot`, `or`, nth, random).
- Important symbols/config: macro engines `FIND_FIRST_BIT`, `FIND_NEXT_BIT`, `FIND_NTH_BIT`; exported fallbacks like `_find_first_bit()`, `_find_next_bit()`, `_find_last_bit()`, `__find_nth_bit()`, `find_next_clump8()`, big-endian `*_le` helpers, and `find_random_bit()`.
- Dependencies/integration: depends on core bitops/bitmap helpers (`__ffs`, `__fls`, `BITMAP_*_MASK`, `hweight_long`, `fns`, `bitmap_weight`, `bitmap_get_value8`) and optional arch overrides via `#ifndef find_*`.
- Risks/study notes: macro-heavy control flow is compact but subtle around bounds/masking; not-found is represented as `size`; little-endian search on big-endian systems is implemented by `swab` munging rather than separate data layouts.
