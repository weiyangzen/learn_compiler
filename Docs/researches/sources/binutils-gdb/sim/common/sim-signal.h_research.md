# Research: sources/binutils-gdb/sim/common/sim-signal.h

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-signal.h`
- Purpose: declares simulator-private signal enum and translation APIs.
- Important symbols: `SIM_SIGNAL` values from `SIM_SIGNONE` through `SIM_SIGABRT`, plus `sim_signal_to_host` and `sim_signal_to_gdb_signal`.
- Dependencies: `gdb/signals.h`.
- Integration role: stable internal signal vocabulary used by stop/halt/reporting code.
- Risks: enum values are simulator-specific, not host/target ABI values; callers must translate explicitly.
- Study notes: small header, but clarifies that the sim has its own signal namespace.
