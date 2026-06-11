# Research: sources/binutils-gdb/gdb/break-catch-sig.c

Source group: `group-000284-0cb52af7d5b9`
Grouped report: `Docs/researches/groups/group-000284-0cb52af7d5b9_research.md`

## `sources/binutils-gdb/gdb/break-catch-sig.c`
- Purpose: implements `catch signal` with optional signal-name/number filtering and an “all” mode that can include GDB-internal signals.
- Important symbols: `struct signal_catchpoint`, global `signal_catch_counts`, `insert_location`/`remove_location` updating counts and calling `signal_catch_update`, `catch_signal_split_args`, and `INTERNAL_SIGNAL`.
- Dependencies: breakpoint/infrun infrastructure, signal name/number conversion helpers, CLI completion/styling, and target waitstatus.
- Integration role: aggregates signal-catching requests and pushes the effective mask into the target/runtime layer.
- Risks: counts are process-global in this file, not visibly per-inferior; `catch signal all` includes signals GDB normally treats specially (`SIGTRAP`, `SIGINT`), which can be disruptive.
- Study notes: empty filter has special semantics: catch all “ordinary” signals, while `all` expands that to include internal ones.
