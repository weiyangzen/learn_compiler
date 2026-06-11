# Research: sources/binutils-gdb/bfd/pdp11.c

Source group: `group-000144-5f1c5d9f206f`
Grouped report: `Docs/researches/groups/group-000144-5f1c5d9f206f_research.md`

## `sources/binutils-gdb/bfd/pdp11.c`
Purpose: full BFD back end for PDP-11 `a.out`, especially 2.11BSD-style files. It handles object recognition, header swap in/out, section layout, symbol/string table I/O, relocation I/O, line lookup, linker symbol ingestion, and final link emission.

Important symbols/configuration: target constants (`TARGETNAME`, `DEFAULT_ARCH`, `TARGET_PAGE_SIZE`, `RELOC_SIZE`), PDP-11-specific on-disk headers (`pdp11_external_exec`, `pdp11_external_nlist`), redefined 16-bit `N_*` symbol codes, and `howto_table_pdp11` for 16/16-pcrel/32 relocations. A notable compatibility hack is `is_stab()`, which disambiguates `.stab` vs normal symbols by checking for `:` in names because PDP-11 `N_EXT` collides with some STABS values. The backend target is published via `const bfd_target MY(vec)`.

Dependencies: heavily layered on generic BFD/a.out infrastructure from `libbfd.h`, `libaout.h`, `aout-target.h`, `bfdlink.h`, `aout/aout64.h`, `aout/stab_gnu.h`, and `aout/ar.h`. Many operations defer to shared helpers/macros like `NAME(aout,...)`, `_bfd_final_link_relocate`, `_bfd_stringtab_*`, and generic link hash utilities.

Integration role: this file is not just a format descriptor; it is the PDP-11 a.out implementation. The `some_aout_object_p`, `mkobject`, `set_section_contents`, `slurp_symbol_table`, `slurp_reloc_table`, `link_add_symbols`, `final_link`, and target jump tables make it the binding point between generic BFD/linker code and PDP-11-specific layout/encoding rules.

Risks: several TODO/unfinished paths are explicit: no V7/overlay/old archive support, unsupported overlays in symbol decoding, TODOs in reloc link-order emission and reloc-address rewriting, and an `internal error` fallback in `swap_exec_header_out`. Relocation handling is highly format-specific and brittle; malformed inputs can fall back to degraded behavior rather than hard failure. The backend also relies on legacy/nonportable conventions such as PDP-endian 32-bit helpers (`bfd_getp32`/`bfd_putp32`) and heuristic executable detection.

Study notes: focus first on `swap_exec_header_in/out`, `adjust_*_magic`, `translate_*_sym_flags`, `pdp11_aout_swap_reloc_in/out`, and `NAME(aout, final_link)`. Those functions explain the ABI layout, symbol model, relocation encoding, and how generic BFD link state is mapped back into PDP-11 a.out output.
