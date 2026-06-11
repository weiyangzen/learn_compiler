# Research: sources/binutils-gdb/zlib/uncompr.c

Source group: `group-000673-7331ecb4d131`
Grouped report: `Docs/researches/groups/group-000673-7331ecb4d131_research.md`

## `sources/binutils-gdb/zlib/uncompr.c`
- Purpose: implements buffer-to-buffer decompression helpers `uncompress2()` and compatibility wrapper `uncompress()`.
- Important symbols/configuration: `uncompress2()` manages an internal `z_stream`, chunks `avail_in/avail_out` using `uInt max = (uInt)-1`, and uses a one-byte fallback buffer when caller passes `*destLen == 0` so incomplete streams can still be detected.
- Dependencies/integration: depends only on public inflate API from `zlib.h`; provides the simplest non-streaming decompression surface for callers that already know output bounds.
- Risks/study notes: caller must provision a large-enough destination and preserve accurate `*sourceLen`; the return mapping intentionally collapses `Z_NEED_DICT` to `Z_DATA_ERROR`; good file for understanding how zlib wraps streaming APIs into convenience functions.
