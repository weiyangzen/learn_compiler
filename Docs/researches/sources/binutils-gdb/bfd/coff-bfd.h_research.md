# Research: sources/binutils-gdb/bfd/coff-bfd.h

Source group: `group-000089-65b269c14d32`
Grouped report: `Docs/researches/groups/group-000089-65b269c14d32_research.md`

## `sources/binutils-gdb/bfd/coff-bfd.h`
- Purpose: public COFF-facing declarations and lightweight data structures used outside the backend core.
- Important symbols/configuration: `struct coff_comdat_info` stores COMDAT-associated symbol identity; `struct coff_section_tdata` is per-section COFF private data including swapped relocs, cached contents, nearest-line cache fields, COMDAT info, and backend-private `tdata`; accessor macros `coff_section_data`, `bfd_coff_get_comdat_section`, and `coff_symbol_from`.
- Dependencies: assumes BFD sections use `used_by_bfd` for backend-private storage and that `bfd_family_coff(...)` plus `tdata.coff_obj_data` identify COFF-backed symbols.
- Integration role: shared contract for consumers that need COMDAT metadata, raw COFF section data, or native symbol access; declares external helpers `bfd_coff_get_syment`, `bfd_coff_get_auxent`, and `bfd_coff_set_symbol_class`.
- Risks: `coff_section_tdata` is a heterogeneous cache bag; correctness depends on backend code populating `used_by_bfd` consistently. Macros expose raw internals with minimal type safety.
- Study notes: this header explains what COFF-specific state BFD attaches to sections and symbols; it is useful context before reading any per-architecture COFF backend.
