# Research: sources/binutils-gdb/sim/or1k/arch.c

Source group: `group-000630-da1df6b97510`
Grouped report: `Docs/researches/groups/group-000630-da1df6b97510_research.md`

## `sources/binutils-gdb/sim/or1k/arch.c`
- Purpose: machine-generated architecture registration table for the OR1K simulator.
- Important symbols/config: `or1k_sim_machs[]` lists available `SIM_MACH` implementations, conditionally including `or32_mach` and `or32nd_mach` behind `HAVE_CPU_OR1K32BF`.
- Dependencies: `sim-main.h`, `bfd.h`, and externally defined machine descriptors.
- Integration role: exposes which CPU/machine variants the OR1K simulator can instantiate.
- Risks: table contents are fully build-flag driven; visible duplication of the same preprocessor guard for both entries suggests variant availability is coupled rather than independently selectable here.
- Study notes: small but central for understanding target selection; behavior beyond registration is not in this subset.
