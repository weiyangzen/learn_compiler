# Research: sources/binutils-gdb/sim/frv/arch.c

Source group: `group-000610-cf08f43f184a`
Grouped report: `Docs/researches/groups/group-000610-cf08f43f184a_research.md`

## `sources/binutils-gdb/sim/frv/arch.c`
- Purpose: machine-generated registry of FR-V machine descriptions exposed to the simulator core.
- Important symbols/config: `frv_sim_machs[]` lists `frv_mach`, `fr550_mach`, `fr500_mach`, `tomcat_mach`, `fr400_mach`, `fr450_mach`, and `simple_mach`, terminated by `0`.
- Dependencies/integration: depends on `sim-main.h` and `bfd.h`; consumed by higher-level FR-V simulator initialization.
- Risks: all entries are gated by `HAVE_CPU_FRVBF`, so model availability is all-or-nothing at this compilation layer.
- Study notes: marked machine-generated with CGEN, so edits should happen in generation inputs, not this file.
