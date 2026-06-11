# Research: sources/binutils-gdb/include/coff/sh.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/coff/sh.h`
- Purpose and integration: Renesas SH COFF/PE target header. It defines accepted SH magics, PE defaults, relocation record layout, and a wide set of SH relocation and linker-relaxation pseudo-relocation types.
- Important symbols and risks: `SH_ARCH_MAGIC_*`, `SHBADMAG`, `struct external_reloc`, and relocation enums such as `R_SH_SWITCH*`, `R_SH_USES`, `R_SH_COUNT`, `R_SH_ALIGN`, `R_SH_CODE`, and `R_SH_LABEL`. Several relocations are linker-internal relaxation markers rather than normal fixups, so treating them uniformly would be wrong.
