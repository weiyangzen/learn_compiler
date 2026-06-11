# Research: sources/binutils-gdb/include/coff/riscv64.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/coff/riscv64.h`
- Purpose and integration: RISC-V64 PE/COFF customization. It defines the machine magic, NT defaults, `_LIT`, and a 14-byte relocation record with explicit swap hooks for the offset field.
- Important symbols and risks: `RISCV64MAGIC`, `BADMAG`, `struct external_reloc`, `SWAP_IN_RELOC_OFFSET`, and `SWAP_OUT_RELOC_OFFSET`. The explicit swap macros signal that generic COFF relocation swapping is insufficient for this target.
