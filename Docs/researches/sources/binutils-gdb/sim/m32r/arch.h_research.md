# Research: sources/binutils-gdb/sim/m32r/arch.h

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/m32r/arch.h`
Generated architectural constants for M32R simulators. It fixes `TARGET_BIG_ENDIAN`, defines integer aliases (`WI`, `UWI`, `AI`, `IAI`), enumerates `MODEL_TYPE` values, and enumerates `UNIT_TYPE` execution resources for different cores; `MAX_UNITS` is `2` despite many unit enums, implying per-insn timing tables use a bounded number of simultaneous unit slots. This header feeds other generated CGEN sources. Risk: model/unit enums are generator-owned ABI, so table order must stay synchronized with generated timing/model code.
