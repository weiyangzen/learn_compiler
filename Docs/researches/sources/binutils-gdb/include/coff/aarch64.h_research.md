# Research: sources/binutils-gdb/include/coff/aarch64.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/coff/aarch64.h`
- Purpose and integration: AArch64 PE/COFF target customization for BFD. It specializes generic COFF definitions with machine magic, PE optional-header magic, relocation record layout, and the Microsoft ARM64 relocation constants.
- Important symbols and risks: `AARCH64MAGIC`, `BADMAG`, `IMAGE_NT_OPTIONAL_HDR64_MAGIC`, `struct external_reloc`, and `IMAGE_REL_ARM64_*`. It depends on `coff/external.h` and the `L_LNNO_SIZE` / `INCLUDE_COMDAT_FIELDS_IN_AUXENT` preconfiguration. Risk is tight coupling to PE/COFF ABI details and the global `BADMAG` override pattern.
