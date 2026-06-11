# Research: sources/binutils-gdb/include/fnmatch.h

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/fnmatch.h`
Purpose: bundled/glibc-derived filename glob matching interface. Important symbols: classic flags `FNM_PATHNAME`, `FNM_NOESCAPE`, `FNM_PERIOD`, GNU extensions `FNM_FILE_NAME`, `FNM_LEADING_DIR`, `FNM_CASEFOLD`, `FNM_NOMATCH`, and prototype for `fnmatch`. Dependencies are minimal; it uses legacy `__P` prototype macro to remain K&R/C89 compatible. Integration role: portable declaration layer when host libc headers are unavailable/incompatible. Risk: duplicate definition conflicts are anticipated by aggressive `#undef`; behavior/extensions vary by `_POSIX_C_SOURCE` and `_GNU_SOURCE`.
