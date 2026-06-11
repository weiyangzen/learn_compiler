# Research: sources/elfutils/backends/i386_reloc.def

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/i386_reloc.def`
Purpose: declarative relocation table for i386 used by backend relocation hook generation via `RELOC_TYPE`. Important config: each entry tags a relocation as valid in `REL`, `EXEC`, and/or `DYN`, including TLS and `IRELATIVE`; integration is through generated code in `common-reloc.c`. Risk/study note: correctness here directly controls symbolic relocation naming/validation, so uncommon TLS descriptor entries and `GOT32X` are worth checking against consumers when debugging loader or linker edge cases.
