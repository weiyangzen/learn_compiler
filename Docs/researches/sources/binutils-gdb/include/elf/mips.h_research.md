# Research: sources/binutils-gdb/include/elf/mips.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/mips.h`
- Purpose: The richest header in this set: MIPS relocations for classic MIPS, MIPS16, microMIPS, TLS, VxWorks-specific relocs, many processor-specific section/program/dynamic tags, symbol-`st_other` encodings, and ABI/ASE/ISA metadata structures.
- Important symbols/configuration: `EF_MIPS_*` packs PIC, ABI, architecture, ASE, machine variant, FP64/NaN2008; section types like `SHT_MIPS_OPTIONS`, `SHT_MIPS_ABIFLAGS`, `SHT_MIPS_XHASH` and structs such as `Elf32_RegInfo`, `Elf_External_ABIFlags_v0`, and special 64-bit relocation layouts (`Elf64_Mips_*Rel[a]`) are central ABI surfaces.
- Dependencies/integration: Declares many BFD swap routines and uses BFD integer types, so this header is both a format spec and part of the C API between generic ELF code and MIPS backends.
- Risks/study notes: This file mixes emitted ABI entities with linker metadata and legacy IRIX/SGI extensions; consumers must not cherry-pick fields casually. Visible macro `#define ELF32_MS_FLAGS(i)     (i) & 0xff)` looks malformed and precedence-unsafe, making it a notable maintenance hazard.
