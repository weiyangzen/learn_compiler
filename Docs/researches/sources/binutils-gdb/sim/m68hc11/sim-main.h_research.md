# Research: sources/binutils-gdb/sim/m68hc11/sim-main.h

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/m68hc11/sim-main.h`
- Purpose: minimal simulator umbrella header for this target.
- Important symbols/configuration: only includes `sim-basics.h` and `sim-base.h`.
- Dependencies/integration: serves as the conventional shared include name expected by the simulator framework and local source files.
- Risks/study notes: no target-local state lives here; real model definitions are in `m68hc11-sim.h`.
