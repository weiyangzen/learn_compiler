# Research: sources/binutils-gdb/gdbsupport/errors.cc

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/errors.cc`
Implements variadic front-ends for warning/error/internal-error APIs, plus `perror_string`, `perror_with_name`, and Windows-specific `strwinerror` / `throw_winerror_with_name`. It integrates all over gdbsupport as the shared fatal/non-fatal reporting layer; the main dependency is that actual sinks (`vwarning`, `verror`, `internal_verror`, etc.) are client-provided.
