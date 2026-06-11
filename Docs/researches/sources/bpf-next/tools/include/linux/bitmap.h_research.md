# Research: sources/bpf-next/tools/include/linux/bitmap.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/include/linux/bitmap.h`
- Bitmap utility layer for tools code, mirroring kernel bitmap helpers. It declares bulk ops (`__bitmap_*`) and defines many optimized inline wrappers for zero/fill/copy/weight/or/and/subset/set/clear/xor plus allocation helpers.
- Important symbols: `DECLARE_BITMAP`, `bitmap_size()`, `bitmap_zero()`, `bitmap_set()`, `bitmap_alloc()/bitmap_zalloc()`, and `bitmap_scnprintf()`. Dependencies include `linux/bitops.h`, `linux/find.h`, and `linux/align.h`.
- Study note: many fast paths key off `small_const_nbits()`, so behavior differs significantly for compile-time-small vs general bitmaps.
