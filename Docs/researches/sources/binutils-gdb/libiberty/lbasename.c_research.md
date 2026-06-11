# Research: sources/binutils-gdb/libiberty/lbasename.c

Source group: `group-000523-b11275cd02fa`
Grouped report: `Docs/researches/groups/group-000523-b11275cd02fa_research.md`

## `sources/binutils-gdb/libiberty/lbasename.c`
- Purpose: libiberty-owned basename helpers that avoid libc basename quirks and preserve pointer-within-input semantics.
- Important symbols/configuration: `unix_lbasename`, `dos_lbasename`, and dispatching `lbasename`; DOS version skips drive prefixes and accepts both slash styles.
- Dependencies/integration: uses `safe-ctype.h` and `filenames.h` separator macros.
- Risks/study notes: intentionally returns the empty suffix after a trailing separator rather than normalizing to `"."` or stripping it. Consumers needing canonical behavior must add their own normalization.
