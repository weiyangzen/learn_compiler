# Research: sources/binutils-gdb/gdb/nat/linux-waitpid.c

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/linux-waitpid.c`
- Purpose: small Linux waitpid wrapper implementation plus human-readable wait-status formatting for debug output.
- Important symbols/configuration: `status_to_str` and `my_waitpid`.
- Dependencies/integration: uses `SYSCALL_SIGTRAP` from `linux-nat.h` and delegates to `gdb::waitpid`, which handles EINTR semantics centrally.
- Risks/study notes: `status_to_str` is for diagnostics only; it assumes a wait status has already been validated with the usual `WIF*` macros.
