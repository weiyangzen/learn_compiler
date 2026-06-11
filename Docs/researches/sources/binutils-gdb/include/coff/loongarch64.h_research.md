# Research: sources/binutils-gdb/include/coff/loongarch64.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/coff/loongarch64.h`
- Purpose and integration: LoongArch64 PE/COFF customization, closely paralleling the modern 64-bit PE target headers. It sets machine magic, NT defaults, and a 14-byte relocation record with an extra offset field.
- Important symbols and risks: `LOONGARCH64MAGIC`, `BADMAG`, `IMAGE_NT_OPTIONAL_HDR64_MAGIC`, `_LIT`, and `struct external_reloc`. The file is mostly policy/constants; risk is duplication-driven drift versus other 64-bit PE headers.
