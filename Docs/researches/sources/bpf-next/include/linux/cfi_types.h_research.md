# Research: sources/bpf-next/include/linux/cfi_types.h

Source group: `group-003748-f9c6bba53dea`
Grouped report: `Docs/researches/groups/group-003748-f9c6bba53dea_research.md`

## `sources/bpf-next/include/linux/cfi_types.h`
Purpose: assembly/C helpers for emitting or referencing KCFI type identifiers, including typed symbol entry macros for assembly and `DEFINE_CFI_TYPE` for exporting a function’s type hash as data. Integration role is low-level binary/toolchain support for indirect-call verification, and risk is mostly build/toolchain sensitivity because behavior depends heavily on `CONFIG_CFI`, assembler context, and compiler-emitted `__kcfi_typeid_*` symbols.
