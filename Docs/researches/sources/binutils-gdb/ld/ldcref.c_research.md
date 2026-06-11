# Research: sources/binutils-gdb/ld/ldcref.c

Source group: `group-000495-acfe2d456b92`
Grouped report: `Docs/researches/groups/group-000495-acfe2d456b92_research.md`

## `sources/binutils-gdb/ld/ldcref.c`
- Purpose: maintains the linker cross-reference table used both for `--cref` style reporting (`output_cref`) and linker-script `NOCROSSREFS` / `NOCROSSREFS_TO` enforcement (`check_nocrossrefs`).
- Important symbols: `struct cref_ref` records per-BFD def/common/undef state; `struct cref_hash_entry` stores one symbol plus linked refs; global `cref_table`, `cref_initialized`, `cref_symcount` track lifetime and sizing; `add_cref` is the primary population hook.
- Dependencies: heavily uses BFD hash allocation/traversal, `bfd_link_hash_lookup` against `link_info.hash`, demangling via `bfd_demangle`, linker-script state via `nocrossref_list`, and file iteration via `lang_for_each_file` / `bfd_map_over_sections`.
- Integration role: symbol collection happens during link symbol processing; `output_cref` emits a sorted symbol→file report; `check_nocrossrefs` validates both global-symbol refs and relocations against local/section symbols by reading symbol tables and relocations from each input BFD.
- Risks: as-needed snapshot/rollback (`handle_asneeded_cref`) depends on raw memcpy restoration of hash entries and ref nodes plus objalloc rollback, so structure/layout assumptions are delicate; relocation scanning is potentially expensive because it rereads symbols and relocs across sections; `check_reloc_refs` assumes section/output-section pointers are usable and reports fatal errors on relocation read failures.
- Study notes: output order is definitions first, then commons, then unresolved refs; dynamic-only definitions are suppressed unless referenced by a non-dynamic object; local-symbol nocrossref enforcement is separate from global-symbol hash traversal.
