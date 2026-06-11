# Research: sources/binutils-gdb/include/elf/arc-cpu.def

Source group: `group-000479-709279ccb789`
Grouped report: `Docs/researches/groups/group-000479-709279ccb789_research.md`

## `sources/binutils-gdb/include/elf/arc-cpu.def`
- Purpose: declarative list of ARC processor variants consumed by macro-based generators.
- Important symbols/configuration: entries invoke macros like `ARC_CPU_TYPE_A7xx`, `ARC_CPU_TYPE_AV2EM`, `ARC_CPU_TYPE_AV2HS`, `ARC_CPU_TYPE_A6xx`; variant names include `arc700`, `nps400`, `em4_fpuda`, `quarkse_em`, `hs38_linux`, `hs4x_rel31`; feature bit combinations use tokens like `CD`, `DPA`, `SPX`, `DPX`; terminates with `ARC_CPU_TYPE_NONE`.
- Dependencies: requires includer-defined macros and feature tokens; by itself it is not a complete C translation unit.
- Integration role: single-source enumerator for ARC CPU name/feature mappings, likely reused to generate tables or enums consistently across assembler/linker/disassembler components.
- Risks: semantics of feature bits are entirely external to this file; because it is macro data, includer contract mistakes can silently generate wrong tables; aliases like `arcem` and `em` share values and need consistent handling.
- Study notes: treat it like `dwarf2.def` but smaller and target-specific. Research the includer macros to understand what artifacts are generated from these CPU rows.
