# Research: sources/binutils-gdb/bfd/coff-tic4x.c

Source group: `group-000091-d5e6fa957af8`
Grouped report: `Docs/researches/groups/group-000091-d5e6fa957af8_research.md`

## `sources/binutils-gdb/bfd/coff-tic4x.c`
- Purpose: BFD backend for TI TMS320C4x COFF variants, including multiple header-endianness/version combinations (`coff0`, `coff1`, `coff2` and `beh` variants).
- Important symbols/configuration: `tic4x_howto_table[]` includes normal and “absolute bank” duplicates of relocations; `ticoff_bfd_is_local_label_name` recognizes TI local labels; `tic4x_relocation` updates relocation addresses during partial relocation; `tic4x_lookup_howto` selects banked howtos based on `r_symndx == -1`; `coff_tic4x_rtype_to_howto` assigns addends for TI “internal relocations.”
- Dependencies: Uses `coff/tic4x.h` constants, TI COFF swap tables (`ticoff0_swap_table`, `ticoff1_swap_table`, `COFF_SWAP_TABLE`), and generic `coffcode.h` target-construction macros.
- Integration role: Bridges TI COFF peculiarities into the generic linker/reader, especially the internal-relocation convention and local-label syntax, then instantiates six concrete `bfd_target` variants with chained fallback vectors.
- Risks: `tic4x_lookup_howto` aborts on unsupported relocation types, so malformed inputs can terminate processing rather than degrade gracefully; symbol index validation is defensive but still falls back to absolute; bank selection depends on the `-1` sentinel and duplicated table ordering.
- Study notes: The most architecture-specific logic is the banked relocation model. Read `tic4x_lookup_howto`, `coff_tic4x_rtype_to_howto`, and the target-creation macros together.
