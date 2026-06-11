# Research: sources/binutils-gdb/sim/rx/err.c

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/rx/err.c`
- Purpose: execution-error policy engine for RX memory/runtime faults.
- Important symbols/config: per-error action table `ee_actions`; default-mode initializers for standalone/debugger; `execution_error` dispatch; `last_error` tracking; override behavior for unwritten-byte reads and corrupt-stack warnings.
- Dependencies/integration: called mainly from `mem.c`, queried/reset by GDB adapter and standalone runner.
- Risks/study notes: “debugger” mode does not itself stop execution here; it records `last_error` and relies on higher-level polling; one prototype mismatch exists in header (`execution_error_error_all` vs implemented `execution_error_ignore_all`/`warn_all`).
