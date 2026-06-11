# Research: sources/binutils-gdb/bfd/cpu-riscv.h

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-riscv.h`
Purpose: interface/header for RISC-V ISA and privileged-spec version mapping. Important symbols: `enum riscv_spec_class`, `struct riscv_spec`, exported spec arrays, macros `RISCV_GET_SPEC_CLASS`, `RISCV_GET_SPEC_NAME`, and helpers `RISCV_GET_ISA_SPEC_CLASS`, `RISCV_GET_PRIV_SPEC_CLASS`, `RISCV_GET_PRIV_SPEC_NAME`. Dependencies/integration: used by code that parses or emits RISC-V attribute/spec metadata. Risks/study notes: the macros depend on enum ordering matching array ordering; adding a spec requires synchronized edits.
