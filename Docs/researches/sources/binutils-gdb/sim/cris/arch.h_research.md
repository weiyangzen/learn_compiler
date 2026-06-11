# Research: sources/binutils-gdb/sim/cris/arch.h

Source group: `group-000603-7605deff2200`
Grouped report: `Docs/researches/groups/group-000603-7605deff2200_research.md`

## `sources/binutils-gdb/sim/cris/arch.h`
Purpose: generated architectural constants/types for CRIS CGEN code. Important content includes `TARGET_BIG_ENDIAN`, word/address type aliases (`WI`, `UWI`, `AI`, `IAI`), `MODEL_TYPE`, `UNIT_TYPE`, and `MAX_UNITS`; these shape how generated decode/engine code interprets machine resources. Dependencies are purely compile-time consumers in generated CRIS sources. Integration role: shared ABI/config header across the CRIS simulator codegen output; study note is that model/unit enums are semantically important for scheduling/profiling but contain no logic here.
