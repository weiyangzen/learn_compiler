# Research: sources/binutils-gdb/sim/riscv/machs.h

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/riscv/machs.h`
- Purpose: enums for RISC-V model IDs and machine attributes.
- Important symbols/config: `MODEL_TYPE` expands `model_list.def` three times for RV32/RV64/RV128; `MACH_ATTR` defines `MACH_RV32I`, `MACH_RV64I`, `MACH_RV128I`.
- Dependencies/integration: included by `machs.c`; enum ordering must align with generated machine/model tables.
- Risks/study notes: model namespace is dense but mechanically generated, so edits should go through `model_list.def`.
