# Research: sources/binutils-gdb/sim/common/sim-watch.h

Source group: `group-000602-397a5e69c891`
Grouped report: `Docs/researches/groups/group-000602-397a5e69c891_research.md`

## `sources/binutils-gdb/sim/common/sim-watch.h`
- Purpose: defines watchpoint types, linked-list storage for active watchpoints, and the watchpoint module installation hook.
- Important symbols: `watchpoint_type` supports `pc`, `clock`, and `cycles`; `sim_watch_point` stores identity, action selection (`interrupt_nr`), periodic/within flags, numeric arguments, scheduled event handle, and linked-list next pointer; `sim_watchpoints` aggregates handler metadata and list head.
- Dependencies: depends on simulator event types (`sim_event`, `sim_event_handler`) and module-install macro types.
- Integration role: target simulators embed or expose `sim_watchpoints` through state macros and optionally override `interrupt_handler`/`interrupt_names` before calling `sim_watchpoint_install`.
- Risks: comments describe future generalization for register watchpoints, but the visible ABI only models PC/time/cycle cases; `interrupt_nr` uses `nr_interrupts` as an overloaded sentinel for breakpoint behavior.
- Study notes: the handler receives a pointer into the interrupt-name vector according to comments, which is an unusual ABI detail worth checking when tracing target-specific handlers.
