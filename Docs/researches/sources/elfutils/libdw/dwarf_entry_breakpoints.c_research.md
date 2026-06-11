# Research: sources/elfutils/libdw/dwarf_entry_breakpoints.c

Source group: `group-004709-a20ba873e667`
Grouped report: `Docs/researches/groups/group-004709-a20ba873e667_research.md`

## `sources/elfutils/libdw/dwarf_entry_breakpoints.c`
- Purpose: finds practical breakpoint locations for entering a function, preferring DWARF prologue-end markers.
- Important symbols: `add_bkpt`, `entrypc_bkpt`, `search_range`, `dwarf_entry_breakpoints`.
- Dependencies: source lines via `dwarf_getsrclines`, address ranges via `dwarf_ranges`, entry PC via `dwarf_entrypc`.
- Integration role: debugger-oriented helper synthesizing user-friendly stop points from line and range metadata.
- Risks: realloc-on-each-breakpoint is simple but inefficient; fallback heuristics (“next line entry in lowest range”) are ad hoc; correctness depends on line table ordering.
- Study notes: uses binary search into `Dwarf_Lines` by address, then scans until `high` for `prologue_end` markers.
