# Research: sources/binutils-gdb/sim/common/cgen-cpu.h

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/cgen-cpu.h`
- Purpose: defines the CGEN-owned per-CPU extension embedded inside `SIM_CPU`.
- Important symbols/config: `typedef struct { ... } CGEN_CPU`; major fields include run state, instruction count, fast/full engine function pointers, `CPU_SCACHE`, IDESC tables, `CGEN_CPU_DESC`, `CGEN_FPU`, disassembler, and write queue.
- Dependencies/integration: this is the hub tying together engine, decode tables, scache, profiling, disassembly, and FP support for generated simulators.
- Risks: layout stability matters because target-specific `SIM_CPU` allocations depend on this embedded struct; several members are initialized lazily.
- Study notes: most `CPU_*` macros used across `sim/common/cgen-*` expand into this structure.
