# Research: sources/binutils-gdb/bfd/coff-i386.c

Source group: `group-000089-65b269c14d32`
Grouped report: `Docs/researches/groups/group-000089-65b269c14d32_research.md`

## `sources/binutils-gdb/bfd/coff-i386.c`
- Purpose: main i386 COFF backend, with optional PE-specific behavior, relocation tables, relocation/link-time logic, and target-vector definitions.
- Important symbols/configuration: `howto_table[]` maps i386/PE relocation encodings to BFD howtos; `coff_i386_reloc()` handles partial-inplace adjustments and common-symbol quirks; `coff_i386_rtype_to_howto()` computes addends for linker relocation; `coff_pe_i386_relocate_section()` handles PE `R_SECTION` fixups before delegating.
- Dependencies: generic BFD/COFF headers, `coff/i386.h`, optional `coff/pe.h`, and `coffcode.h`; PE behavior is controlled by `COFF_WITH_PE`.
- Integration role: defines both the generic i386 COFF target and, when enabled, PE/bigobj variants. It wires backend hooks (`coff_bfd_reloc_type_lookup`, `coff_rtype_to_howto`, optional local-label classifier) into `coffcode.h`.
- Relocation details: `CALC_ADDEND` is a backend macro that corrects addends for common symbols and PC-relative cases; `coff_i386_reloc()` compensates for COFF relocatable-link behavior and for PE/non-PE interoperability; `in_reloc_p()` controls `.reloc` emission for PE.
- PE-specific logic: `coff_pe_i386_relocate_section()` resolves `R_SECTION` relocations to 1-based output-section indexes and suppresses them from later generic processing by zeroing the type.
- Risks: several comments describe hacky or format-dependent compensation, especially around PE PC-relative handling and common-symbol adjustment; `coff_i386_reloc_type_lookup()` calls `BFD_FAIL()` on unsupported codes instead of quietly returning `NULL`.
- Study notes: the file mixes three layers: relocation encoding, COFF/PE format quirks, and final `bfd_target` declaration. Follow the data flow from `howto_table[]` to `coff_i386_rtype_to_howto()` to `coff_i386_reloc()`.
