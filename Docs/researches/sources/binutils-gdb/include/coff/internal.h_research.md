# Research: sources/binutils-gdb/include/coff/internal.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/coff/internal.h`
- Purpose and integration: BFD’s canonical in-memory COFF/PE/XCOFF/ECOFF representation layer. It defines internal file/optional/section/symbol/aux/reloc structs, COFF storage classes and type macros, PE directory/debug records, and PE/XCOFF/ECOFF-specific internal extensions.
- Important symbols and risks: `internal_filehdr`, `internal_aouthdr`, `internal_scnhdr`, `internal_syment`, `internal_auxent`, `internal_reloc`, `IMAGE_DATA_DIRECTORY`, and many storage-class/type constants (`C_EXT`, `DT_PTR`, `SYM_V_*`). This is an ABI-heavy header: unions mix serialized values with host pointers, many fields are target-overloaded, and some flags alias across ecosystems (`F_SHROBJ`/`F_DLL`).
