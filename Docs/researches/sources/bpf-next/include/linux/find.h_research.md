# Research: sources/bpf-next/include/linux/find.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/find.h`
- Purpose: generic bitmap bit-search API with inline small-constant fast paths and iterator macros.
- Important symbols: `find_next_bit`, `find_next_zero_bit`, `find_first_bit`, `find_nth_bit`, combined searches (`and`, `andnot`, `or`), endian-specific `_le` variants, wraparound helpers, and iteration macros like `for_each_set_bit`, `for_each_set_bitrange`, `for_each_set_clump8`.
- Dependencies/integration: only meant to be included via `<linux/bitmap.h>`; relies on bitops helpers, `small_const_nbits()`, `GENMASK`, `__ffs`, `ffz`, `fns`, and byteorder handling.
- Risks/study notes: the inline small-bitmap path is important for codegen and constant folding. Big-endian `_le` helpers explicitly `swab()` words, which is easy to overlook when debugging cross-endian bitmap semantics.
