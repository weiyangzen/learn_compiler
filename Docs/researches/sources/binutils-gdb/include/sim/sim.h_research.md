# Research: sources/binutils-gdb/include/sim/sim.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/sim/sim.h`
- Purpose: core simulator API between GDB and simulator implementations.
- Important symbols: opaque `SIM_DESC`, `SIM_OPEN_KIND`, `SIM_RC`, main lifecycle/memory/register/control APIs (`sim_open`, `sim_load`, `sim_create_inferior`, `sim_read`, `sim_write`, `sim_fetch_register`, `sim_resume`, `sim_stop_reason`, etc.), and `enum sim_stop`.
- Integration role: central abstract interface used by GDB to host either hardware-style or process-style simulators.
- Risks/study notes: comments are part of the contract, especially around stand-alone vs debugger mode and around return conventions for register access; legacy behaviors remain documented (`sim_fetch_register` ignoring length and returning `-1`), so callers may need compatibility handling.
