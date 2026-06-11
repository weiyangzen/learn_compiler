# Research: sources/binutils-gdb/sim/common/sim-signal.c

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-signal.c`
- Purpose: translation between simulator-internal `SIM_SIGNAL` values and host/GDB signal numbers.
- Important symbols: `sim_signal_to_host`, `sim_signal_to_gdb_signal`, Windows fallback definitions for missing host signal macros.
- Dependencies: host `<signal.h>`, GDB signal enums, simulator I/O for unknown-signal diagnostics.
- Integration role: isolates host/debugger signal mapping from engine and stop-reason code.
- Risks: mapping is partial and case-by-case; unknown values only log then fall back to `SIGHUP`/`1` or `GDB_SIGNAL_HUP`.
- Study notes: comments explain the design intent well: not all host signals are portable, and debugger-facing behavior matters more than literal host fidelity.
