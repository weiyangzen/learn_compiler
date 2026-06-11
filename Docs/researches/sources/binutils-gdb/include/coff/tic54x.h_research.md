# Research: sources/binutils-gdb/include/coff/tic54x.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/coff/tic54x.h`
- Purpose and integration: TIC54x/TIC5x customization layer over `coff/ti.h`. It sets target ids, chooses COFF1 for compatibility, and adds page-encoding macros used by GDB/BFD for program/data/I/O address spaces.
- Important symbols and risks: `PG_PROG`, `PG_DATA`, `PG_IO`, `PAGE_MASK`, `ADDR_MASK`, `PG_TO_FLAG`, `FLAG_TO_PG`, and `NEEDS_PAGE(C_EXT)`. Address values can carry page metadata in upper bits, so callers must mask/unmask carefully.
