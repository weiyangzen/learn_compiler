# Research: sources/binutils-gdb/zlib/gzguts.h

Source group: `group-000672-af164769aa4d`
Grouped report: `Docs/researches/groups/group-000672-af164769aa4d_research.md`

## `sources/binutils-gdb/zlib/gzguts.h`
- Purpose: internal header for all `gz*` operations, centralizing portability macros, hidden visibility, large-file and Windows handling, buffer defaults, gzip mode constants, and the full `gz_state` struct. Important configuration includes `_LARGEFILE64_SOURCE`, `ZLIB_INTERNAL`, `NO_GZCOMPRESS`, `DEF_MEM_LEVEL`, `GZBUFSIZE`, `GZ_READ/GZ_WRITE`, `LOOK/COPY/GZIP`, and `GT_OFF()`.
- Dependencies/integration: includes `zlib.h` plus libc/platform headers and declares shared helpers like `gz_error()` and `gz_intmax()`. Risks/study notes: this is implementation-private ABI; many files cast `gzFile` to `gz_statep`, so layout stability matters internally and platform macro combinations materially change behavior.
