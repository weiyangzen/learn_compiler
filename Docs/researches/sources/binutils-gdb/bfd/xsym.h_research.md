# Research: sources/binutils-gdb/bfd/xsym.h

Source group: `group-000153-c81cd171709e`
Grouped report: `Docs/researches/groups/group-000153-c81cd171709e_research.md`

## `sources/binutils-gdb/bfd/xsym.h`
Purpose: public/internal schema for the xSYM backend. It defines version constants, sentinel values, enums for storage/module/scope kinds, and C representations of all major xSYM tables plus the backend state container `bfd_sym_data_struct`.

Important symbols/configuration: version strings are Pascal-style literals like `"\013Version 3.2"`. Sentinel macros distinguish 3.2-era 16-bit markers (`0xffff`, `0xfffe`) from 3.4-era 32-bit markers, but the normalized aliases (`BFD_SYM_END_OF_LIST`, etc.) point at 3.4 values, so parser code must explicitly choose the right width/version-specific constant. Table structs/unions encode the file format directly: `bfd_sym_header_block` holds per-table `bfd_sym_table_info`; unions like `bfd_sym_file_references_table_entry` and `bfd_sym_contained_variables_table_entry` model tagged record variants. `BFD_SYM_CVTE_SCA`, `BFD_SYM_CVTE_LA_MAX_SIZE`, and `BFD_SYM_CVTE_BIG_LA` control CVTE address interpretation.

Dependencies: includes `sysdep.h`, `bfd.h`, and `<stdio.h>`. The declarations assume BFD scalar types and consumers in `xsym.c` or adjacent dump/debug code.

Integration role: this header is the ABI contract between the xSYM parser and the rest of BFD. It documents the on-disk model well enough for fetch/print helpers to share data structures without duplicating layout knowledge. The large extern list exposes nearly every parser/fetch/display routine, suggesting use by other BFD utilities, not just the target probe.

Risks: many fields are stored as `unsigned long` even when on-disk encodings differ by version or are 16-bit, so portability depends on parser discipline rather than type width. The include guard name `__xSYM_H__` uses a reserved identifier form. Several unions rely on the caller interpreting `type` correctly; misuse can silently read the wrong variant. Comments describe intended semantics, but some tables mentioned here are unimplemented in `xsym.c`, so the schema overstates functional coverage.

Study notes: this header is the best map of xSYM table relationships: RTE owns resource ranges of MTEs; MTE links to CMTE/CVTE/CLTE/CTTE/CSNTE chains; TTE indexes variable-length TINFO records; FRTE/FITE bridge source files back to modules/statements. Reading the comments is necessary to understand why the fetch code computes offsets the way it does.
