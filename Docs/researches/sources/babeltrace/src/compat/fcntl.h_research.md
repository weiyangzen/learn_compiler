# Research: sources/babeltrace/src/compat/fcntl.h

Source group: `group-000011-149f36b0923d`
Grouped report: `Docs/researches/groups/group-000011-149f36b0923d_research.md`

## `sources/babeltrace/src/compat/fcntl.h`
- Purpose: portable `posix_fallocate()` wrapper with native, Windows, and manual fallback implementations.
- Important symbols/configuration: `bt_posix_fallocate()` forwards to system `posix_fallocate` when available, uses Win32 file APIs on MinGW, or emulates allocation by read-rewrite plus zero-fill loops otherwise.
- Dependencies/integration: includes `common/common.h` for abort support on unrecoverable Windows pointer-restore failure.
- Risks: fallback path can be slow for large regions, may surface `EINTR` through `pread`/`pwrite`, and mutates file contents by rewriting existing bytes to force allocation.
- Study notes: the non-native fallback is about space reservation semantics, not sparse-file preservation.
