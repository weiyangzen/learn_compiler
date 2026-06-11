# Research: sources/bpf-next/drivers/s390/char/tape.h

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/char/tape.h`
- Purpose: central tape-driver contract header defining device state, request state, discipline callbacks, debug macros, and CCW builder helpers.
- Important symbols/config: `struct tape_request`, `struct tape_device`, `struct tape_discipline`, enums `tape_state`, `tape_medium_state`, `tape_op`, and inline CCW constructors like `tape_ccw_cc()` / `tape_ccw_end_idal()`.
- Dependencies/integration/risks/study notes: depends on ccw, idal, mtio, timers, workqueues, and the s390 debug feature; this is the ABI between `tape_core`, `tape_std`, device disciplines, and frontends; study the request lifecycle and `request->callback` conventions first, since almost every file builds on them.
