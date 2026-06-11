# Research: sources/binutils-gdb/gdb/break-catch-fork.c

Source group: `group-000284-0cb52af7d5b9`
Grouped report: `Docs/researches/groups/group-000284-0cb52af7d5b9_research.md`

## `sources/binutils-gdb/gdb/break-catch-fork.c`
- Purpose: implements `catch fork` and `catch vfork` catchpoints.
- Important symbols: `struct fork_catchpoint`, `is_vfork`, target insert/remove hooks for fork vs vfork, `breakpoint_hit` matching `TARGET_WAITKIND_FORKED` or `TARGET_WAITKIND_VFORKED`, and `catch_fork_command_1`.
- Dependencies: generic catchpoint framework, target waitstatus, inferior PID handling, MI async reasons.
- Integration role: event-level process-creation stops surfaced through the same breakpoint UI/reporting machinery as other catchpoints.
- Risks: stop reporting only records the child `ptid_t` from the last hit; behavior is tightly coupled to target support for dedicated fork/vfork catchpoints.
- Study notes: creation is centralized through `create_fork_vfork_event_catchpoint`, with command context encoding temporary/permanent and fork/vfork flavor.
