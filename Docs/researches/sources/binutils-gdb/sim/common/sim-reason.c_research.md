# Research: sources/binutils-gdb/sim/common/sim-reason.c

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-reason.c`
- Purpose: generic implementation of `sim_stop_reason`.
- Important symbols: `sim_stop_reason`, `STATE_ENGINE(sd)`, `sim_signal_to_gdb_signal`.
- Dependencies: engine stop state and signal translation layer.
- Integration role: converts internal engine reason/signal bookkeeping into the external stop reason API expected by GDB/frontends.
- Risks: only handles `sim_exited`, `sim_stopped`, and `sim_signalled`; unexpected reasons abort the process.
- Study notes: tiny but important boundary between engine-internal stop bookkeeping and debugger-visible reporting.
