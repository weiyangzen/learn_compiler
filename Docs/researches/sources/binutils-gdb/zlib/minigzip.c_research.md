# Research: sources/binutils-gdb/zlib/minigzip.c

Source group: `group-000673-7331ecb4d131`
Grouped report: `Docs/researches/groups/group-000673-7331ecb4d131_research.md`

## `sources/binutils-gdb/zlib/minigzip.c`
- Purpose: example CLI that mimics a minimal subset of `gzip`/`gunzip` behavior on top of zlib’s `gz*` API.
- Important symbols/configuration: `GZ_SUFFIX`, `BUFLEN`, `MAX_NAME_LEN`, `SET_BINARY_MODE`, optional `USE_MMAP`, and `outmode` (`"wb6 "` plus strategy/level edits from flags) control behavior; `error()`, `gz_compress()`, `gz_uncompress()`, `file_compress()`, and `file_uncompress()` are the main helpers.
- Dependencies/integration: depends on public `zlib.h`, stdio, platform-specific file APIs, and optionally `mmap`; exercises `gzopen/gzdopen/gzread/gzwrite/gzclose/gzerror`.
- Risks/study notes: intentionally limited error handling and filename handling; unconditionally unlinks originals after successful conversion; `file_uncompress()` strips suffix with `outfile[len-3] = '\0'`, which matches `.gz` length but is brittle for platform-specific suffix variants like `-gz`.
