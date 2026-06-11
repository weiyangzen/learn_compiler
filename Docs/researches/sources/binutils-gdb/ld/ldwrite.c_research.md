# Research: sources/binutils-gdb/ld/ldwrite.c

Source group: `group-000496-d8107d8f61b5`
Grouped report: `Docs/researches/groups/group-000496-d8107d8f61b5_research.md`

## `sources/binutils-gdb/ld/ldwrite.c`
- Purpose: converts linker-script statements and section mappings into BFD `link_order` chains, optionally splits oversized output sections, then invokes `bfd_final_link`.
- Important symbols: `build_link_order()` handles statement kinds that produce bytes/relocs/indirections/padding; `split_sections()` enforces `--split-by-reloc` / `--split-by-file`; `clone_section()` synthesizes split output sections and section symbols.
- Dependencies: consumes `statement_list` via `lang_for_each_statement`, reads `link_info`, `config.split_by_*`, statement structs from `ldlang.h`, and BFD section/link-order APIs.
- Integration role: final bridge between linker-script AST/layout state and backend emission.
- Notable behavior: data statements honor endianness quirks for “unknown endian” targets; reloc statements may target sections or symbols; input sections with `SEC_NEVER_LOAD` become fill data rather than indirect mappings.
- Risks/study notes: section splitting mutates link-order chains and output sections in place; unsplittable names (`.stab*str`, `$GDB_STRINGS$`) are special-cased. `clone_section()` also creates/defines a corresponding section symbol in the linker hash, so split logic affects symbol space as well as layout.
