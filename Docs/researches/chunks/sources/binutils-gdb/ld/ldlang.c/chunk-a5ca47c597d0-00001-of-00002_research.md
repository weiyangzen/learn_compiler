## `sources/binutils-gdb/ld/ldlang.c` (chunk 1/2)

**Purpose**  
Core linker-script / linker-language engine for `ld`. In this visible half, it builds and mutates the linker’s internal statement tree, opens input/output BFDs, resolves wildcard script matches, maps input sections to output sections, sizes/layouts sections, manages memory regions, drives plugin/LTO rescans, emits map-file data, and coordinates CTF/start-stop/common/orphan handling.

**Important symbols and state**  
- Global AST/state roots: `statement_list`, `lang_os_list`, `file_chain`, `input_file_chain`, `stat_ptr`, `abs_output_section`.
- Allocation arenas: `stat_obstack`, `map_obstack`, `matching_obstack`, `pt_obstack`; almost all linker-language nodes live in obstacks.
- Input/output globals: `output_target`, `entry_symbol`, `entry_section`, `current_target`, `input_flags`, `delete_output_file_on_failure`.
- Wildcard machinery:
  - Fast-path matchers: `is_simple_wild`, `match_simple_wild`, `name_match`, `spec_match`.
  - Prefix-tree index: `struct prefixtree`, `ptroot`, `insert_prefix_tree`, `resolve_wild_sections`, `resolve_wilds`.
  - Match recording: `add_matching_section`, `walk_wild`, `walk_wild_section_match`.
- Output section registry: `output_section_statement_table`, `lang_output_section_statement_lookup`, `next_matching_output_section_statement`.
- Memory regions: `lang_memory_region_lookup`, `lang_memory_region_alias`, `lang_memory_default`, `lang_set_flags`.
- Input file lifecycle: `new_afile`, `lang_add_input_file`, `lookup_name`, `load_symbols`, `open_input_bfds`, `ldlang_add_file`.
- Layout/sizing pipeline:
  - Section attachment: `lang_add_section`, `map_input_to_output_sections`, `lang_place_orphans`.
  - Size/layout passes: `lang_size_sections_1`, `lang_size_sections`, `lang_relax_sections`, `lang_check_section_addresses`.
  - Placement helpers: `lang_insert_orphan`, `lang_output_section_find_by_flags`, `insert_os_after`, `size_input_section`.
- Symbol helpers: `ldlang_add_undef`, `lang_place_undefineds`, `lang_mark_undefineds`, `ldlang_add_require_defined`, start/stop logic (`lang_init_start_stop`, `lang_finalize_start_stop`).
- Optional CTF path under `ENABLE_LIBCTF`: `ldlang_open_ctf`, `lang_merge_ctf`, `lang_write_ctf`.

**Dependencies**  
- Heavy dependence on BFD/libbfd APIs for section/object/archive manipulation, symbol tables, formats, target selection, relaxation, GC, common-symbol definition, and private backend merges.
- Tight coupling to other `ld` subsystems:
  - parser/lexer: `ldgram`, `ldlex`, `yyparse`
  - expression evaluator: `ldexp`
  - emulation hooks: `ldemul_*`
  - file opening/script loading: `ldfile_*`
  - constructor/set handling: `ldctor_*`
  - output writing: `ldwrite`
  - plugin/LTO support: `plugin_call_all_symbols_read`, `link_info.lto_plugin_active`
- ELF- and CTF-specific branches are prominent; behavior differs materially by target flavour.

**Integration role**  
This file is the orchestration layer between parsed linker scripts, command-line semantics, and low-level BFD link state. `lang_process()` is the main driver: it opens output, loads inputs, runs plugin hooks, resolves wildcards, performs GC/reloc checks, maps sections, handles orphans, merges metadata, sizes/relaxes sections, finalizes synthetic symbols, validates layout, and sets the entry point.

**Notable behaviors / design points**  
- Wildcard resolution is optimized with a prefix tree so section-name globbing does not require full `fnmatch` for every section/pattern pair.
- Output-section lookup supports duplicates and constraint variants, not just a single section per name.
- Section placement is multi-pass and stateful: assignments, region origins, relaxation, relro adjustment, and LMA propagation all feed back into later passes.
- `--enable-non-contiguous-regions` changes core invariants: sections may be tentatively matched multiple times, overflowing input sections are removed from current output-section children and retried elsewhere.
- The file also owns map-file reporting, so many layout structures double as reporting structures (`map_head`, `map_tail`, symbol-sort userdata).

**Risks / sharp edges visible here**  
- Very large mutable global state; correctness depends on pass ordering and reset functions like `lang_reset_memory_regions()` and `reset_resolved_wilds()`.
- Complex intrusive list surgery in orphan placement, plugin insertion, and `INSERT BEFORE/AFTER`; easy area for ordering regressions.
- `input_statement_is_archive_path()` temporarily writes through `sep` into `file_spec`, so callers must pass writable storage.
- Recursive traversals over groups/sections/statements can get deep; only nested group depth is explicitly bounded (`MAX_NESTED_GROUP_DEPTH`).
- Output-section flags are synthesized incrementally from input sections and script section types; mixed inputs can silently clear flags like `SEC_MERGE`/`SEC_STRINGS`.
- Non-contiguous-region mode has warning-only branches that can materially change section assignment behavior.
- CTF handling mutates `.ctf` input sections in-place and suppresses duplicates via `SEC_EXCLUDE`; failures degrade output metadata rather than hard-failing.

**Study notes**  
- Read `lang_process()` first; it is the control-flow spine for the whole linker-language phase.
- Then trace one vertical slice:
  1. `lang_add_wild` / parser-built AST
  2. `resolve_wilds`
  3. `map_input_to_output_sections`
  4. `lang_size_sections_1`
  5. `lang_do_assignments`
- For linker-script semantics, the most important local abstractions are:
  - statement lists (`lang_statement_union_type`)
  - output-section statements
  - input statements
  - wildcard statements
  - memory regions
- This chunk ends mid-function (`lang_add_string`), so parser-construction helpers and later routines are only partially visible here.
