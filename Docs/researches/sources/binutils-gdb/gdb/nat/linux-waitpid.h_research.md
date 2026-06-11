# Research: sources/binutils-gdb/gdb/nat/linux-waitpid.h

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/linux-waitpid.h`
- Purpose: declarations for the Linux waitpid wrapper and status formatter.
- Important symbols/configuration: `my_waitpid`, `status_to_str`.
- Dependencies/integration: shared by Linux-native ptrace/process code that wants EINTR-safe waits and debug logging.
- Risks/study notes: none beyond ordinary waitpid semantics; the abstraction is intentionally thin.
