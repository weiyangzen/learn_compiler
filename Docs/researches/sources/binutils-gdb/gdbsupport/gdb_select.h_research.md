# Research: sources/binutils-gdb/gdbsupport/gdb_select.h

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/gdb_select.h`
Declares `gdb_select` plus `interruptible_select`, the latter layering quit-flag semantics over blocking select. This is a portability/event-loop boundary; dependencies on external quit-flag machinery are intentional and not implemented here.
