# Research: sources/binutils-gdb/gdb/linespec.c

Source group: `group-000323-40f0ad0e6081`
Grouped report: `Docs/researches/groups/group-000323-40f0ad0e6081_research.md`

## `sources/binutils-gdb/gdb/linespec.c`
- Purpose: implements GDB’s linespec pipeline from text/location-spec input to `std::vector<symtab_and_line>`, including lexing, parsing, symbol lookup, canonicalization, multi-match selection, and completion.
- Important symbols:
  `linespec`, `linespec_state`, `linespec_parser`, `collect_info` carry parse/search state; `linespec_token` and `linespec_token_type` define the lexer; `linespec_complete_what` drives completion mode; `decode_line_full`, `decode_line_1`, `parse_linespec`, `convert_linespec_to_sals`, `location_spec_to_sals`, `linespec_complete` are the main entry points.
- Parsing/configuration details: recognizes filenames, functions, labels, line offsets, convenience/history variables, address expressions, Objective-C selectors, Ada operators, and trailing keywords (`if`, `thread`, `task`, `inferior`, `-force-condition`). `DECODE_LINE_FUNFIRSTLINE` and `DECODE_LINE_LIST_MODE` materially change SAL generation. Canonical names are accumulated in `canonical_names` to support filtering and multi-location UX.
- Dependencies/integration: tightly coupled to symbol tables (`symtab`, `block_symbol`, `minimal_symbol`), program spaces/objfiles, language hooks (`language_defn`, C++/ObjC/Ada helpers), completion subsystem, and breakpoint/location APIs via `location_spec`. It is the bridge between CLI/UI location syntax and architecture/debug-info-backed code locations.
- Risks/interesting edge cases: lexer is intentionally permissive and packed with language/path exceptions (`::`, Windows drive letters, `[abi:...]`, templates, `operator<`, commas in signatures), so regressions are easy. `compare_msymbols` appears suspicious: `compare_pspace (a.objfile->pspace (), a.objfile->pspace ())` compares `a` to itself, so sorting by program space for minimal symbols is effectively broken in this snippet. State depends on `current_program_space/current_language`, so context switching must remain correct.
- Study notes: read in flow order `parse_linespec` -> `linespec_parse_basic` -> `find_linespec_symbols`/`find_label_symbols` -> `convert_linespec_to_sals`; then study completion (`linespec_complete`) separately, because it reuses parser state but follows different error-tolerant rules.
