# Research: sources/binutils-gdb/libbacktrace/posix.c

Source group: `group-000511-65c1c80f9515`
Grouped report: `Docs/researches/groups/group-000511-65c1c80f9515_research.md`

## `sources/binutils-gdb/libbacktrace/posix.c`
- Purpose: POSIX file open/close helpers for libbacktrace.
- Important symbols: `backtrace_open`, `backtrace_close`.
- Key behavior: opens read-only with `O_BINARY`/`O_CLOEXEC` portability fallbacks, optionally treats `ENOENT` and `EACCES` as “does not exist”, and best-effort sets `FD_CLOEXEC` via `fcntl`.
- Dependencies: `open`, `close`, optional `fcntl`, error callback API.
- Integration role: common file-descriptor entry point for executable/shared-object readers.
- Risks: intentionally conflates permission denial with absence in one mode; `fcntl` failure is ignored.
- Study notes: small but policy-relevant wrapper because object loaders use its `does_not_exist` semantics.
