# Research: sources/binutils-gdb/bfd/coff-tic54x.c

Source group: `group-000091-d5e6fa957af8`
Grouped report: `Docs/researches/groups/group-000091-d5e6fa957af8_research.md`

## `sources/binutils-gdb/bfd/coff-tic54x.c`
- Purpose: BFD backend for TI TMS320C54x COFF, with special support for its unusual 32-bit byte layout and multiple TI COFF header variants.
- Important symbols/configuration: `tic54x_getl32`, `tic54x_putl32`, and `tic54x_getl_signed_32` implement the architecture’s mixed word/longword octet order; `bfd_ticoff_set_section_load_page` / `bfd_ticoff_get_section_load_page` encode page info in `lma`; `tic54x_howto_table[]` defines normal-bank and absolute-bank relocation forms plus `STAB`; `coff_tic54x_rtype_to_howto` and `tic54x_lookup_howto` implement TI internal relocation handling.
- Dependencies: Uses `coff/tic54x.h` for relocation/page constants, `coffcode.h` for the generic COFF engine, and TI swap tables for COFF v0/v1/v2 variants.
- Integration role: Publishes six explicit `bfd_target` descriptors instead of macro-generated ones, mainly to customize data accessors and mixed header/data endianness. It also overrides local-label recognition and section page encoding.
- Risks: The custom 32-bit load/store logic is easy to break and ABI-critical; relocation bank selection again hinges on `r_symndx == -1`; unsupported relocation types only set `howto = NULL` after an error, so downstream behavior depends on callers handling that cleanly.
- Study notes: This file’s core is not just relocation mapping but data representation. The custom 32-bit accessor trio is the first thing to understand before the target vectors.
