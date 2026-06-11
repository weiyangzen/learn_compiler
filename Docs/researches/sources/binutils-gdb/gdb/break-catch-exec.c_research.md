# Research: sources/binutils-gdb/gdb/break-catch-exec.c

Source group: `group-000284-0cb52af7d5b9`
Grouped report: `Docs/researches/groups/group-000284-0cb52af7d5b9_research.md`

## `sources/binutils-gdb/gdb/break-catch-exec.c`
- Purpose: implements `catch exec`/`tcatch exec` as target event catchpoints.
- Important symbols: `struct exec_catchpoint`, target hooks `target_insert_exec_catchpoint`/`target_remove_exec_catchpoint`, `breakpoint_hit` matching `TARGET_WAITKIND_EXECD`, and shared parser helper `ep_parse_optional_if_clause`.
- Dependencies: generic breakpoint/catchpoint framework, inferior PID selection, MI async reason reporting, and target waitstatus.
- Integration role: translates exec events from the target into normal breakpoint stop reporting and persistence/recreation behavior.
- Risks: filtering is only via optional condition string and target event kind; `exec_pathname` is only meaningful immediately after a hit.
- Study notes: `ep_parse_optional_if_clause` is reused by other catchpoint files, so its parsing constraints affect multiple commands.
