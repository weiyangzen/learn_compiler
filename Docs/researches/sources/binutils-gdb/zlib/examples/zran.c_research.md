# Research: sources/binutils-gdb/zlib/examples/zran.c

Source group: `group-000672-af164769aa4d`
Grouped report: `Docs/researches/groups/group-000672-af164769aa4d_research.md`

## `sources/binutils-gdb/zlib/examples/zran.c`
- Purpose: example/library-style implementation of random access over deflate/zlib/gzip streams by building block-boundary access points and later re-inflating from the nearest checkpoint. Core symbols are `deflate_index_build()`, `deflate_index_extract()`, `add_point()`, `WINSIZE`, `CHUNK`, and mode constants `RAW/ZLIB/GZIP`.
- Dependencies/integration: uses public zlib internals exposed through API behavior such as `inflate(..., Z_BLOCK)`, `inflatePrime()` or the `NOPRIME` fallback, `inflateSetDictionary()`, and `inflateReset2()`; pairs with `zran.h` and optional `TEST` main. Risks/study notes: memory cost is roughly 32 KiB per access point, correctness depends on preserving prior window bytes and exact bit offsets, and multi-member gzip support adds tricky trailer/header transitions during extraction.
