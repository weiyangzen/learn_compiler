# Research: sources/binutils-gdb/include/coff/external.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/coff/external.h`
- Purpose and integration: generic external COFF record definitions used by many targets. It provides baseline on-disk structs for file headers, optional headers, section headers, line numbers, symbols, and aux entries, with compile-time hooks to suppress or customize pieces.
- Important symbols and risks: `FILHDR`, `AOUTHDR`, `SCNHDR`, `LINENO`, `SYMENT`, `AUXENT`, plus size macros like `FILHSZ`, `SCNHSZ`, `SYMESZ`, `AUXESZ`. It depends on caller-defined knobs such as `L_LNNO_SIZE`, `INCLUDE_COMDAT_FIELDS_IN_AUXENT`, and `DO_NOT_DEFINE_*`. Main risk is that inclusion contracts are strict: wrong predefines produce structurally wrong ABI definitions.
