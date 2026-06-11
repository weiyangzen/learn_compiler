# Research: sources/binutils-gdb/sim/common/sim-io.h

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-io.h`
- Purpose: declarations for the simulator I/O abstraction layer.
- Important symbols: wrappers for file ops, stdout/stderr/stderr-filtered printing, `sim_io_error`, `sim_io_poll_quit`, `sim_io_poll_read`, `sim_io_stat`, `sim_io_fstat`.
- Dependencies: `SIM_DESC`, stdarg, integer and stat types, `ATTRIBUTE_PRINTF`.
- Integration role: stable API boundary used across options, profiling, load, and signal code.
- Risks: `sim_io_poll_read` contract explicitly returns `-1`/EAGAIN for “not ready”, so callers need to preserve that distinction.
- Study notes: read with `sim-io.c`; the header alone shows which host services are intentionally abstracted.
