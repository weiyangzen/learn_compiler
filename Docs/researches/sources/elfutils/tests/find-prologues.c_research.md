# Research: sources/elfutils/tests/find-prologues.c

Source group: `group-004722-96bb4756f4de`
Grouped report: `Docs/researches/groups/group-004722-96bb4756f4de_research.md`

## `sources/elfutils/tests/find-prologues.c`
Purpose: prints function entry PCs and `dwarf_entry_breakpoints` results, optionally filtered by shell-style patterns. Important symbols: `handle_function`, `fnmatch`, `dwarf_entrypc`, `dwarf_entry_breakpoints`, CU iteration through `dwfl_nextcu`. Dependencies/integration: `libdwfl`/`libdw`. Risk: skips inline functions and relies on debug info having entry breakpoint metadata. Study note: this is a consumer of prologue-analysis support rather than a producer of it.
