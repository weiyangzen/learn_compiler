# Research: sources/binutils-gdb/libiberty/mkstemps.c

Source group: `group-000523-b11275cd02fa`
Grouped report: `Docs/researches/groups/group-000523-b11275cd02fa_research.md`

## `sources/binutils-gdb/libiberty/mkstemps.c`
- Purpose: libc replacement for `mkstemps`, creating a unique temp file from a template with suffix preservation.
- Important symbols/configuration: requires six `X` characters before the suffix; uses static `letters[]`, static evolving `value`, `TMP_MAX` retry loop, `gettimeofday`/`getpid` for entropy, and `open(..., O_CREAT|O_EXCL, 0600)`.
- Dependencies/integration: used by `make-temp-file.c`; depends on `open`, `errno`, and optional `gettimeofday`.
- Risks/study notes: entropy is modest and designed for collision avoidance, not secrecy. On exhaustion it zeroes `pattern[0]` and returns `-1`, which callers must tolerate.
