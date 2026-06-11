# Research: sources/binutils-gdb/bfd/cofflink.c

Source group: `group-000093-9c67c965658b`
Grouped report: `Docs/researches/groups/group-000093-9c67c965658b_research.md`

## `sources/binutils-gdb/bfd/cofflink.c`
Purpose: COFF backend linker implementation. It adds COFF object/archive symbols to the linker hash table, performs final COFF output emission, relocates input sections, handles PE-specific directives, and writes global/local symbol tables plus relocations/line numbers.

Important symbols and flows:
- Hash-table setup: `_bfd_coff_link_hash_newfunc`, `_decoration_hash_newfunc`, `_bfd_coff_link_hash_table_init`, `_bfd_coff_link_hash_table_create`, `_bfd_coff_debug_merge_hash_newfunc`.
- Symbol ingestion: `_bfd_coff_link_add_symbols`, `coff_link_add_object_symbols`, `coff_link_check_archive_element`, `coff_link_add_symbols`.
- Final link driver: `_bfd_coff_final_link` computes file positions, counts relocs/linenos, allocates work buffers, streams input BFDS through `_bfd_coff_link_input_bfd`, then writes globals, relocs, stabs strings, and final string table.
- Input-object integration: `_bfd_coff_link_input_bfd` filters/rewrites symbols, fixes aux references, relocates line numbers, relocates contents, and records reloc symbol fixups for later global-symbol emission.
- Global symbol output: `_bfd_coff_write_global_sym`, `_bfd_coff_write_task_globals`.
- Reloc-only link orders: `_bfd_coff_reloc_link_order`.
- Generic relocation engine: `_bfd_coff_generic_relocate_section`.
- PE `.drectve` processing: `process_embedded_commands`, with `-attr`, `-heap`, `-stack`, `-aligncomm`.

Dependencies and integration:
- Depends on `coffgen.c` services for reading external symbols/relocs/string tables and on backend hooks such as `_bfd_coff_adjust_symndx`, `bfd_coff_relocate_section`, `bfd_coff_rtype_to_howto`.
- Uses BFD generic linker/hash infrastructure, PE metadata (`pe_data`), stabs merging, and section/link-order machinery.
- Acts as the bridge from normalized per-object COFF data to final linked COFF output.

Risks:
- `_bfd_coff_link_input_bfd` is dense and highly stateful: symbol stripping, aux-index rewriting, `.bf` chaining, `C_FILE` fixing, and reloc symbol remapping all interact.
- Relocatable-link path keeps deferred global reloc indices via `rel_hashes`; bugs here can produce bad relocation symbol indices late in the link.
- PE special cases are embedded throughout: section symbols, weak externals, `.drectve`, COMDAT/string pooling, relocation overflow encoding.
- Debug-type deduplication for `C_ENTAG`/`C_STRTAG`/`C_UNTAG` is heuristic and only compares visible structure/element info from this file.

Study notes:
- Read in two passes: first symbol-table construction and bookkeeping, then section-content relocation/output.
- `h->indx` has sentinel meanings: `-1` unseen, `-2` must-write-later global, `-3` discarded/loaded-archive special case.
- The file is linker-policy heavy, unlike `coffgen.c`, which is more format-normalization heavy.
