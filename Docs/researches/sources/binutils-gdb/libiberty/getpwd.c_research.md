# Research: sources/binutils-gdb/libiberty/getpwd.c

Source group: `group-000523-b11275cd02fa`
Grouped report: `Docs/researches/groups/group-000523-b11275cd02fa_research.md`

## `sources/binutils-gdb/libiberty/getpwd.c`
- Purpose: cached current-working-directory helper that prefers `$PWD` when it matches `.`.
- Important symbols/configuration: `getpwd` caches both success (`pwd`) and failure (`failure_errno`); on POSIX-ish hosts it validates `$PWD` with `stat`, otherwise falls back to repeated `getcwd` with exponentially growing buffers.
- Dependencies/integration: uses `libiberty` allocators, `stat`, `getenv`, `getcwd/getwd`, and many host macros.
- Risks/study notes: cache assumes no intervening `chdir`, which is documented but easy to violate. Failure is also cached, so transient errors may persist for the process lifetime.
