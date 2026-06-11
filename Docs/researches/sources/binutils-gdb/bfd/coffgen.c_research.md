# Research: sources/binutils-gdb/bfd/coffgen.c

Source group: `group-000093-9c67c965658b`
Grouped report: `Docs/researches/groups/group-000093-9c67c965658b_research.md`

## `sources/binutils-gdb/bfd/coffgen.c`
Purpose: generic COFF object-file support shared across BFD backends, with explicit separation from target-specific behavior. It covers COFF object recognition/loading, section creation, symbol/relocation/lineno I/O, symbol normalization/mangling for output, debug-line lookup, cached-info cleanup, and COFF-specific section GC.

Important symbols and flows:
- `make_a_section_from_file` maps `internal_scnhdr` to `asection`, resolves long section names, applies `bfd_coff_*_hook` callbacks, and optionally compresses/decompresses DWARF-like debug sections.
- `coff_object_p` and `coff_real_object_p` read headers, validate optional header size, set file flags, install `tdata`, swap section headers, and build BFD sections.
- Symbol-table APIs: `coff_get_symtab_upper_bound`, `coff_canonicalize_symtab`, `_bfd_coff_internal_syment_name`, `coff_get_normalized_symtab`, `_bfd_coff_get_external_symbols`, `_bfd_coff_read_string_table`, `_bfd_coff_free_symbols`.
- Output-side symbol rewriting: `coff_renumber_symbols`, `coff_mangle_symbols`, `coff_write_symbol`, `coff_write_alien_symbol`, `coff_write_native_symbol`, `coff_write_symbols`, `coff_write_linenumbers`.
- Relocation helpers: `bfd_coff_read_internal_relocs`, `coff_get_reloc_upper_bound`.
- Debug lookup: `coff_find_nearest_line_with_names`, `coff_find_nearest_line`, `coff_find_inliner_info`.
- GC/link support: `_bfd_coff_gc_sections`, mark/sweep helpers, `_bfd_coff_section_already_linked`, `_bfd_coff_group_name`.

Dependencies and integration:
- Heavy use of BFD core allocation/I/O/error APIs, COFF backend hooks (`bfd_coff_*`), ELF/DWARF helpers, stab helpers, hash tables, PE-specific COMDAT handling, and compression helpers from `compress.c`.
- Integration point between raw COFF disk data and normalized in-memory BFD sections/symbols; backends customize behavior through hooks rather than editing this file.

Risks:
- Many correctness branches depend on target hooks; wrong hook behavior can silently corrupt symbol values, section flags, or relocation interpretation.
- Several legacy-format edge cases are defended with ad hoc checks; malformed aux counts, string offsets, `.debug` offsets, and relocation indices remain high-risk fuzzing surfaces.
- Symbol rewriting is stateful and order-sensitive (`C_FILE`, `.bf`, weak externals, section symbols), so subtle reordering bugs can break output symbol tables.
- GC and nearest-line logic mix COFF, DWARF, stabs, and rebasing heuristics; easy area for stale-cache or off-by-one issues.

Study notes:
- Read this as the COFF “orchestration” layer: parse file -> normalize sections/symbols -> link/write -> query debug info.
- The long-name handling has two encodings: classic decimal `/123` and LLVM base64 `//...`.
- Compression support is opt-in and limited to debug-like sections named `.debug_*`, `.zdebug_*`, `.gnu.debuglto_.debug_*`, `.gnu.linkonce.wi.*`.
