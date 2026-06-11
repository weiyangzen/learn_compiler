# Research: sources/binutils-gdb/binutils/addr2line.c

Source group: `group-000154-aadc342d3636`
Grouped report: `Docs/researches/groups/group-000154-aadc342d3636_research.md`

## `sources/binutils-gdb/binutils/addr2line.c`
- Purpose: implements the `addr2line` CLI, translating addresses or `symbol+offset` expressions into source file, line, discriminator, and optionally function/inlining information.
- Important symbols/configuration: global option state (`unwind_inlines`, `with_addresses`, `with_functions`, `do_demangle`, `pretty_print`, `base_names`), `demangle_flags`, symbol table cache (`symcount`, `syms`), lookup helpers `slurp_symtab`, `find_address_in_section`, `find_offset_in_section`, `lookup_symbol`, `translate_addresses`, and `process_file`.
- Dependencies: BFD for object/archive parsing and line lookup, ELF backend metadata for sign-extension handling, libiberty demangling/argv expansion/xmalloc, gettext, and `bucomm` helpers such as `set_default_bfd_target`, `print_version`, `list_supported_targets`.
- Integration role: one of the simpler front-end tools built from shared Binutils support; reuses shared localization and target-selection behavior, but most logic is local to translating PCs via `bfd_find_nearest_line_discriminator` and `bfd_find_inliner_info`.
- Risks/study notes: many globals make control flow stateful; `lookup_symbol` is linear over `syms` and demangles repeatedly on fallback; `is_symbol` uses heuristics that can misclassify some hex-like identifiers; ELF sign-extension logic is architecture-sensitive and worth tracing if address interpretation looks wrong.
