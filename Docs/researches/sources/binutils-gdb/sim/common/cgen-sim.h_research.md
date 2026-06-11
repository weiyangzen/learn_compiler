# Research: sources/binutils-gdb/sim/common/cgen-sim.h

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/cgen-sim.h`
- Purpose: umbrella include for CGEN-based simulators.
- Important symbols/config: includes `cgen-defs`, scache/fpu/par/cpu/trace headers, then machine-generated `cpuall.h`.
- Dependencies/integration: expected include order after `sim-base.h`; centralizes common/generated CGEN simulator dependencies.
- Risks: generated `cpuall.h` is required for a usable build.
- Study notes: this is the main entry point a CGEN target would include instead of manually assembling headers.
