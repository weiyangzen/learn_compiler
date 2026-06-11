# Research: sources/binutils-gdb/include/coff/sym.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/coff/sym.h`
- Purpose and integration: in-memory definition of the MIPS/Third Eye ECOFF symbol/debug model. It defines the semantic objects used by ECOFF readers/writers: symbolic header, file/procedure descriptors, symbols, externals, type info, aux entries, optimization records, and file indirection.
- Important symbols and risks: `HDRR`, `FDR`, `PDR`, `SYMR`, `EXTR`, `TIR`, `RNDXR`, `AUXU`, `OPTR`, and extensive comments describing encounter order and field meaning. The design relies heavily on bitfields and historical `long`/`bfd_vma` sizing, so host ABI assumptions and swap correctness matter.
