# Research: sources/elfutils/backends/mips_symbol.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/mips_symbol.c`
Purpose: simple relocation typing for MIPS, including ELF64 packed relocation decoding. Important symbols: `mips_reloc_simple_type`, `ELF64_MIPS_R_TYPE1(type)`, and dependency on `ebl->elf->class`. Integration role: maps packed or plain relocation IDs to width types used by relocation readers; risk is that only the first relocation slot in a packed MIPS64 relocation word is considered.
