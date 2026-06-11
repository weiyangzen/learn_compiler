# Research: sources/binutils-gdb/sim/m32r/arch.c

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/m32r/arch.c`
Machine-generated table of supported M32R simulator machines. `m32r_sim_machs[]` conditionally lists `m32r_mach`, `m32rx_mach`, and `m32r2_mach` depending on compile-time `HAVE_CPU_*` macros, terminating with `0` for libsim discovery. Integration role is simple but required for simulator selection. Study note: supported variants are decided at build time, not runtime probing.
