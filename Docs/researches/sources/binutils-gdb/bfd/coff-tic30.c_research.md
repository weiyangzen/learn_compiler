# Research: sources/binutils-gdb/bfd/coff-tic30.c

Source group: `group-000091-d5e6fa957af8`
Grouped report: `Docs/researches/groups/group-000091-d5e6fa957af8_research.md`

## `sources/binutils-gdb/bfd/coff-tic30.c`
- Purpose: BFD COFF backend for TI TMS320C30 objects. It wires TMS320C30 relocation semantics into the generic `coffcode.h` framework and publishes the `tic30_coff_vec` target descriptor.
- Important symbols/configuration: `tic30_coff_howto_table[]` defines 16/24/32-bit absolute relocs, `LDP`, and 16-bit PC-relative relocations; `tic30_coff_reloc_type_lookup` and `tic30_coff_reloc_name_lookup` map generic BFD relocation codes and names into that table; `rtype2howto` performs on-disk `r_type` to `howto` conversion; `BADMAG`, `TIC30`, `SWAP_*_RELOC_*`, `CALC_ADDEND`, and `RELOC_PROCESSING` customize `coffcode.h`.
- Dependencies: Relies on `coff/tic30.h` for relocation/magic constants, `coff/internal.h` and `libcoff.h` for internal COFF structures/macros, and `coffcode.h` for the generic backend implementation.
- Integration role: Provides a big-endian data / little-endian header target (`tic30_coff_vec`), exposing standard COFF object/archive/link hooks while overriding relocation decoding and symbol-index handling.
- Risks: Unknown relocation types silently become `NULL` howtos; bad symbol indices only warn and fall back to the absolute section; addends are taken directly from `r_offset`, so correctness depends on TI COFF encoding conventions matching this assumption.
- Study notes: This file is small and mostly declarative; the key reading path is `howto` table layout, `reloc_processing`, then the target vector fields consumed by `coffcode.h`.
