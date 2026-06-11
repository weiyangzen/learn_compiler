# Research: sources/binutils-gdb/zlib/examples/zpipe.c

Source group: `group-000672-af164769aa4d`
Grouped report: `Docs/researches/groups/group-000672-af164769aa4d_research.md`

## `sources/binutils-gdb/zlib/examples/zpipe.c`
- Purpose: minimal public-domain example of correct streaming compression (`def()`) and decompression (`inf()`) over `FILE *`, with `CHUNK`-sized buffers and explicit cleanup on I/O or zlib failures. Important symbols are `SET_BINARY_MODE`, `def`, `inf`, `zerr`, and `main`.
- Dependencies/integration: depends only on stdio/assert/string and public `zlib.h`; demonstrates canonical loop shape for `deflate()`/`inflate()` and stdin/stdout CLI use. Risks/study notes: example quality is high, but it is intentionally narrow; `assert()` guards internal assumptions only in debug builds, and decompression stops at end-of-stream even if the file contains trailing data.
