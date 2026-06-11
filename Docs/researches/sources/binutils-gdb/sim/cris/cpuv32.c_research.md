# Research: sources/binutils-gdb/sim/cris/cpuv32.c

Source group: `group-000603-7605deff2200`
Grouped report: `Docs/researches/groups/group-000603-7605deff2200_research.md`

## `sources/binutils-gdb/sim/cris/cpuv32.c`
Purpose: generated accessor wrappers for the CRIS v32 CPU family, analogous to `cpuv10.c` but for the richer v32 register/flag model. Important symbols are `crisv32f_h_*_{get,set}` accessors for PC, ACR/general/special registers, condition bits, privilege/mode bits, prefix state, kernel SP, and v32-specific flag variants. Dependencies are the v32 macro definitions from its generated headers plus `sim-main.h`/`cgen-ops.h`. Integration role: callable accessor layer for CGEN/runtime integration; visible study note is that v32 exposes substantially more architectural mode state than v10, so downstream code must distinguish families carefully.
