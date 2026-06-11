# Research: sources/binutils-gdb/sim/frv/arch.h

Source group: `group-000610-cf08f43f184a`
Grouped report: `Docs/researches/groups/group-000610-cf08f43f184a_research.md`

## `sources/binutils-gdb/sim/frv/arch.h`
- Purpose: machine-generated FR-V architectural metadata and compile-time enums.
- Important symbols/config: target endianness (`TARGET_BIG_ENDIAN`), type aliases (`WI`, `UWI`, `AI`, `IAI`), `MODEL_TYPE` enum, and a very large `UNIT_TYPE` enum describing execution/resource units across FR-V variants.
- Dependencies/integration: shared by generated FR-V simulator code that needs model/unit identifiers.
- Risks: `MAX_UNITS` is defined as `1`, which is easy to misread alongside the large `UNIT_TYPE` enum; it likely refers to another abstraction, so code must not conflate the two.
- Study notes: also CGEN-generated; treat as derived ABI/config data, not hand-maintained logic.
