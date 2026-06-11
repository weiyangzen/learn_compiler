# Research: sources/binutils-gdb/sim/cris/arch.c

Source group: `group-000603-7605deff2200`
Grouped report: `Docs/researches/groups/group-000603-7605deff2200_research.md`

## `sources/binutils-gdb/sim/cris/arch.c`
Purpose: machine-generated CRIS simulator machine list, exposing the set of compiled-in `SIM_MACH` descriptors. Important symbol is `cris_sim_machs[]`, which conditionally includes `crisv10_mach` and `crisv32_mach` under `HAVE_CPU_*` feature macros and terminates with `0`. Dependencies are `sim-main.h`, `bfd.h`, and the externally defined machine descriptors. Integration role: runtime architecture selection/registration entry point; risk is low, limited to build-configuration mismatches where a desired CPU family is not compiled in.
