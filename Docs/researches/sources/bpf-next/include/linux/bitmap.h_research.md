# Research: sources/bpf-next/include/linux/bitmap.h

Source group: `group-003745-110178ceac2f`
Grouped report: `Docs/researches/groups/group-003745-110178ceac2f_research.md`

## `sources/bpf-next/include/linux/bitmap.h`
Purpose: core kernel bitmap API over `unsigned long[]`, with generic declarations plus many `static inline` fast paths for compile-time-small bitmaps.

Important symbols/configuration: allocation APIs (`bitmap_alloc*`, `devm_bitmap_*`), word-mask helpers (`BITMAP_FIRST_WORD_MASK`, `BITMAP_LAST_WORD_MASK`, `bitmap_size()`), optimized mutators/query ops (`bitmap_zero/fill/copy/and/or/xor/...`), region helpers (`bitmap_find_next_zero_area*`, `bitmap_*_region`), format conversion (`bitmap_from_arr32/64`, `bitmap_to_arr32/64`, `BITMAP_FROM_U64`), and bitfield accessors (`bitmap_read/write`, `bitmap_get_value8/set_value8`). Optimization hinges on `small_const_nbits()`, `__builtin_constant_p()`, alignment checks, endianness, and `BITS_PER_LONG`.

Dependencies: builds on `linux/bitops.h`, `linux/bits.h` via macros such as `GENMASK`, `BIT_WORD`, `hweight_long`, `find_next_bit`, plus `string.h` for `memcpy/memset` and architecture bitops from lower layers.

Integration role: this is the shared bitset abstraction used across scheduler, cpumasks, storage metadata, and allocators. It bridges architecture-neutral callers to either fully inlined single-word code or out-of-line `lib/bitmap.c` implementations.

Risks: semantics differ between “logical nbits” and whole-word backing storage; `bitmap_zero/fill()` intentionally touch tail bits to word boundary, so callers needing strict tail clearing must use `bitmap_copy_clear_tail`, `bitmap_clear`, or masks. Cross-width conversion paths are architecture-sensitive; comments highlight 64-bit array casts that can otherwise overrun or misorder data on BE/LE combinations. `bitmap_read/write()` only define behavior for `1..BITS_PER_LONG`.

Study notes: useful patterns are “small constant bitmap => single-register code” and “generic fallback => `__bitmap_*`”. `bitmap_scatter/gather` are worth remembering as dense/sparse remapping helpers, and `bitmap_weight_from()` shows a compact partial-range population-count pattern.
