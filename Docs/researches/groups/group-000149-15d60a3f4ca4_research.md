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

## `sources/binutils-gdb/bfd/som.h`
Purpose: internal SOM backend declarations and private data layout shared by `som.c` and SOM-aware producers like GAS.

Important symbols/configuration:
- `som_symbol_type`: extends `asymbol` with SOM type, PA-RISC arg reloc/privilege data, symbol-table index, relocation frequency, and string-table offset.
- `som_exec_data`: copied private executable metadata (`system_id`, `exec_flags`, `version_id`) used across objcopy/strip.
- `somdata` / `som_data_struct`: per-BFD SOM private state, including headers, saved sym/string tables, file offsets, sorted symbols, and line info.
- `som_copyable_section_data_struct` and `som_section_data_struct`: per-section private data for SOM-only fields, relocation stream caching, and generated space/subspace dictionaries.
- Macros like `obj_som_*`, `som_section_data`, `som_symbol_data` centralize access to private storage.
- Relocation aliases (`R_HPPA_*`) map generic HPPA/GAS concepts to SOM relocation codes.

Dependencies and integration:
- Pulls in `libhppa.h` plus SOM ABI headers (`som/aout.h`, `som/lst.h`, `som/internal.h`).
- Exposes the backend entry points used by assemblers and BFD clients: section/subsection attribute setters, symbol type setter, aux-header attachment, compilation-unit attachment, relocation generation, and SOM-symbol-to-section mapping.

Integration role:
- Defines the contract between generic BFD objects and SOM-specific metadata that cannot fit in base `asection`/`asymbol`.
- Enables code sharing with GAS by mirroring ELF-style `tc_data` usage and by publishing relocation alias macros.

Risks:
- `som_symbol_data(symbol)` is a raw cast, so callers must ensure symbols are actually `som_symbol_type`.
- Bitfields in `som_copyable_section_data_struct` encode ABI-significant state; silent truncation or copying errors would corrupt emitted SOM metadata.
- Private data ownership is split between objalloc-backed BFD allocations and malloc/free paths in `som.c`, so lifecycle assumptions matter.

Study notes:
- Read this file before `som.c`; it defines the private-memory model that most backend logic mutates.
- The relocation aliases clarify how “generic HPPA” relocations get lowered into SOM-specific fixups.

## `sources/binutils-gdb/bfd/srec.c`
Purpose: BFD backend for Motorola S-record input/output, including an extended “symbolsrec” variant that embeds a simple symbol table in the text stream.

Important symbols/configuration:
- Global output knobs: `_bfd_srec_len` controls payload bytes per record; `_bfd_srec_forceS3` forces 32-bit-address `S3` output.
- In-memory output buffering: `srec_data_list_struct` stores pending address/data chunks sorted by address.
- Symbol support: `struct srec_symbol` plus `srec_new_symbol`, `srec_canonicalize_symtab`, `srec_write_symbols`.
- Input pipeline: `srec_object_p` / `symbolsrec_object_p` -> `srec_scan` -> lazily materialized section contents via `srec_read_section` / `srec_get_section_contents`.
- Output pipeline: `srec_set_section_contents` accumulates chunks; `srec_write_record`, `srec_write_section`, `srec_write_terminator` serialize them.

Dependencies and integration:
- Uses generic BFD sections/symbols but no relocation support.
- Depends on hex helpers from `safe-ctype.h` and `libiberty` (`hex_init`, `hex_value`, `hex_p`).
- Publishes two `bfd_target`s: `srec_vec` and `symbolsrec_vec`.

Integration role:
- Imports sparse ASCII address/data streams as one or more contiguous BFD sections.
- Exports allocated/loadable sections back into ordered S-record streams for tools like `objcopy`.
- Optional symbol-mode makes BFD interoperate with ICE/debugger-style nonstandard S-record symbol blocks.

Risks:
- Parsing is single-pass and strict; malformed line structure, checksum mismatch, or unexpected characters hard-fail the load.
- Section grouping depends on contiguous addresses encountered during scan; out-of-order but overlapping data becomes multiple sections rather than merged content.
- `_bfd_srec_len` is mutable global state, so callers changing it affect all later S-record output in-process.

Study notes:
- `srec_scan` is the key reader: it both validates records and decides section boundaries.
- Writer logic is intentionally simple: collect chunks first, then emit header, sorted records, and terminator.

## `sources/binutils-gdb/bfd/stab-syms.c`
Purpose: tiny utility translation layer from numeric stab codes to printable names for BFD clients such as `nm`.

Important symbols/configuration:
- Includes `aout/stab.def` through macro remapping so the file generates a `switch` table without duplicating definitions.
- `EXTRA_SYMBOLS` adds non-stab but nm-relevant names like `N_SETA`, `N_SETT`, `N_INDR`, `N_WARNING`.
- Sole exported function: `bfd_get_stab_name(int code)`.

Dependencies and integration:
- Depends on `libaout.h`, `aout/aout64.h`, and the stab definition table in `aout/stab.def`.
- Pure lookup helper; no target-specific state and no file I/O.

Integration role:
- Centralizes symbolic names for stab/debug symbol printing across BFD tools.
- The duplicate-handling macro choice means the first definition wins when stab codes alias.

Risks:
- Behavior is table-driven by included headers; any upstream stab-definition changes alter output names here automatically.
- Returns `NULL` for unknown codes, so callers must handle missing names.

Study notes:
- This file is mostly macro metaprogramming; the real “data source” is `aout/stab.def`.
- Useful to inspect alongside nm/debug-symbol formatting code rather than in isolation.
