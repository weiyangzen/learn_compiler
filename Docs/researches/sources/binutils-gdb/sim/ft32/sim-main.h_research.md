# Research: sources/binutils-gdb/sim/ft32/sim-main.h

Source group: `group-000616-24de944a634b`
Grouped report: `Docs/researches/groups/group-000616-24de944a634b_research.md`

## `sources/binutils-gdb/sim/ft32/sim-main.h`
- Purpose: minimal FT32 sim umbrella header.
- Important symbols/config: only includes `sim-basics.h` and `sim-base.h`; no FT32-specific hooks or state live here.
- Dependencies: generic sim framework only.
- Integration role: used so FT32 sources can include a target-local `sim-main.h` while still following the shared simulator include convention.
- Risks: none in isolation; most FT32-specific definitions live elsewhere (`ft32-sim.h`).
- Study notes: this file exists mainly for target consistency, not behavior.
