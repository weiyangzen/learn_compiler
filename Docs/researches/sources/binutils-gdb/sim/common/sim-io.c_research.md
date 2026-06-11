# Research: sources/binutils-gdb/sim/common/sim-io.c

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-io.c`
- Purpose: host I/O adapter layer around `host_callback`, plus polling/printf/error utilities.
- Important symbols: `sim_io_*` wrappers, `sim_io_error`, `sim_io_poll_quit`, `sim_io_poll_read`, static `poll_quit_count`, `CURRENT_STDIO` switch.
- Dependencies: `host_callback` API, simulator stop/event control, host `fcntl`/`read` when available.
- Integration role: normalizes file, terminal, printing, and quit-poll behavior for the rest of the simulator so most code never touches host APIs directly.
- Risks: `sim_io_poll_read` reaches into callback internals (`fdmap`, `last_errno`) and toggles nonblocking flags directly; comments call this out as architectural debt.
- Study notes: important for understanding standalone-vs-GDB I/O behavior and how async interrupt polling reaches `sim_stop`.
