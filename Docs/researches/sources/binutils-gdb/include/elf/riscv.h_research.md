# Research: sources/binutils-gdb/include/elf/riscv.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/riscv.h`
- Purpose: RISC-V ELF ABI header with dynamic/static relocations, relaxation-related relocs, `e_flags` for RVC/FP ABI/RVE/TSO, section/program types for attributes, object attribute tags, and `STO_RISCV_VARIANT_CC`.
- Dependencies/integration: Uses `elf/reloc-macros.h` plus `libiberty.h`; shared by assembler/linker/dynamic-loader/readelf layers.
- Risks/study notes: After the enum, the header redefines several names (`R_RISCV_RVC_LUI`, `R_RISCV_GPREL_I`, etc.) as internal relaxation macros beyond `R_RISCV_max`; that name reuse is easy to trip over in code review and preprocessing. `R_RISCV_DELETE*` are internal-only pipeline markers, not public ABI relocs.
