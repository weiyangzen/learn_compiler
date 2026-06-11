# Research: sources/binutils-gdb/gdb/break-catch-load.c

Source group: `group-000284-0cb52af7d5b9`
Grouped report: `Docs/researches/groups/group-000284-0cb52af7d5b9_research.md`

## `sources/binutils-gdb/gdb/break-catch-load.c`
- Purpose: implements `catch load` and `catch unload` for shared-library events, with optional regex filtering.
- Important symbols: `struct solib_catchpoint`, `regex`/`compiled`, `check_status` filtering against `current_program_space->added_solibs` or `deleted_solibs`, and `add_solib_catchpoint`.
- Dependencies: breakpoint framework, program-space and solib bookkeeping, regex support, and shlib event breakpoints.
- Integration role: library load/unload monitoring built on top of existing shared-library event handling rather than explicit target insertion.
- Risks: `insert_location`/`remove_location` are no-ops; actual triggering depends on shared-library event machinery already existing. `breakpoint_hit` scans other breakpoints for `bp_shlib_event`, so behavior is coupled to broader breakpoint state.
- Study notes: unlike most catchpoints here, this is mostly post-filtering over program-space solib deltas.
