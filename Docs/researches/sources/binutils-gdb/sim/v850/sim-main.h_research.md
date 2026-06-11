# Research: sources/binutils-gdb/sim/v850/sim-main.h

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/v850/sim-main.h`
Purpose: thin V850 simulator umbrella header. Important content is conditional inclusion of `sim-signal.h` and `v850-sim.h` depending on generated compilation-unit macros like `SEMANTICS_C`, `SUPPORT_C`, `ENGINE_C`, and `IDECODE_C`, plus the TODO about moving includes into igen outputs. Study note: this file exists mainly to keep generated and hand-written simulator code compiling with the right shared type definitions.
