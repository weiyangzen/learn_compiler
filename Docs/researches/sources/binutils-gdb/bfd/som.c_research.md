# Research: sources/binutils-gdb/bfd/som.c

Source group: `group-000149-15d60a3f4ca4`
Grouped report: `Docs/researches/groups/group-000149-15d60a3f4ca4_research.md`

## `sources/binutils-gdb/bfd/som.c`
Purpose: full BFD backend for HP PA-RISC SOM, covering object recognition, section/subspace construction, symbol and string tables, relocation/fixup encoding and decoding, executable/archive metadata, and target-vector registration (`hppa_som_vec`).

Important symbols/configuration:
- Compatibility and format constants: `CPU_PA_RISC*`, `_PA_RISC_ID`, `EXEC_AUX_ID`, `SOM_TMP_BUFSIZE`, `SOM_ALIGN`, archive constants.
- Relocation machinery: `reloc_queue`, `som_fixup_formats[256]`, `som_hppa_howto_table[]`, `hppa_som_reloc`, `hppa_som_gen_reloc_type`, `som_write_fixups`, `som_set_reloc_info`.
- Object/header translation: `som_swap_*_in/out` family for SOM headers, spaces, subspaces, aux headers, exec headers, LST headers.
- Object lifecycle: `som_object_p` -> `setup_sections` -> `som_object_setup` for reading; `som_write_object_contents` -> `som_prep_headers` -> `som_begin_writing` -> `som_finish_writing` for writing.
- Symbol handling: `som_bfd_derive_misc_symbol_info`, `som_build_and_write_symbol_table`, `som_slurp_symbol_table`, `som_decode_symclass`.
- Archive/LST support: `som_slurp_armap`, `som_write_armap`, `som_bfd_count_ar_symbols`, `som_bfd_ar_write_symbol_stuff`.

Dependencies and integration:
- Built on core BFD facilities (`bfd_*`, `_bfd_*`, section/symbol abstractions, target jump tables).
- Uses SOM ABI definitions from `som.h`, `som/reloc.h`, `som/aout.h`, `som/lst.h`, `som/internal.h`, and archive layout from `aout/ar.h`.
- Exposes GAS-facing helpers such as `bfd_som_set_section_attributes`, `bfd_som_set_subsection_attributes`, `bfd_som_set_symbol_type`, `bfd_som_attach_*`, `hppa_som_gen_reloc_type`.

Integration role:
- Bridges generic BFD relocs/symbols/sections into SOM’s space/subspace and fixup-stream model.
- Preserves HP-UX/OSF quirks when reading executables and archives.
- Supplies objcopy/strip-compatible private-data copy hooks and symbol/line lookup fallbacks.

Risks:
- Relocation processing is highly stateful; `R_PREV_FIXUP`, override records, rounding/call modes, and symbol reordering make correctness fragile.
- Many “should never happen” paths call `abort()`, so malformed or unsupported cases can terminate rather than degrade.
- Executable layout logic embeds historical HP-UX loader/linker behavior; changes elsewhere in BFD section semantics could subtly break output.
- Some fuzz-hardening exists, but fixup parsing and archive-chain walking still depend on multiple bounds/order assumptions.

Study notes:
- For reading, follow `som_object_p`, `setup_sections`, `som_slurp_symbol_table`, `som_slurp_reloc_table`.
- For writing, focus on `som_prep_for_fixups`, `som_write_fixups`, and `som_finish_writing`.
- The core conceptual mismatch is that SOM relocations are streamed transformations, not independent patch records.
