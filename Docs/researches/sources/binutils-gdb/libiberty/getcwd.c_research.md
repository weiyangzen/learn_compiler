# Research: sources/binutils-gdb/libiberty/getcwd.c

Source group: `group-000523-b11275cd02fa`
Grouped report: `Docs/researches/groups/group-000523-b11275cd02fa_research.md`

## `sources/binutils-gdb/libiberty/getcwd.c`
- Purpose: emulates `getcwd` using legacy `getwd`.
- Important symbols/configuration: allocates when `buf == NULL`, enforces a caller-provided `len`, uses local `ourbuf[MAXPATHLEN]`, sets `errno` to `ERANGE` or `ENOMEM`.
- Dependencies/integration: relies on `getwd`, `malloc`, and `strcpy`; intended only for hosts lacking a native `getcwd`.
- Risks/study notes: inherits `getwd` limitations and fixed-size local buffer assumptions. The implementation copies into a buffer of size `len` but only checks path length against `len`, not whether `MAXPATHLEN` was sufficient to obtain the path in the first place.
