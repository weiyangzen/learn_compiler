# Research: sources/binutils-gdb/include/elf/xgate.h

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/elf/xgate.h`
Purpose: ELF machine description for XGATE, centered on relocations plus `e_flags` and symbol attribute bits. Important symbols: `elf_xgate_reloc_type` includes ordinary absolute/PC-relative relocations, immediates of unusual widths, GNU vtable GC relocations, and linker-relaxation markers `R_XGATE_RL_JUMP`/`R_XGATE_RL_GROUP`; header flags include ABI bits `EF_XGATE_ABI`, scalar model selectors `E_XGATE_I32`/`E_XGATE_F64`, machine mask/value, and `STO_XGATE_INTERRUPT`. Dependency is again `elf/reloc-macros.h`; integration is with assembler/linker/debugger interpretation of object attributes. Risk: `e_flags` bitfields are compact and architecture-specific, so incorrect masking or merging can silently misclassify ABI/machine mode.
