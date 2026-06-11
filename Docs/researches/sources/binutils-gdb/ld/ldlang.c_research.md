# Research: sources/binutils-gdb/ld/ldlang.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/ld/ldlang.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/ld/ldlang.c/chunk-a5ca47c597d0-00001-of-00002_research.md` |
| 2 | 262144-318457 | `Docs/researches/chunks/sources/binutils-gdb/ld/ldlang.c/chunk-a5ca47c597d0-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a5ca47c597d0-00001-of-00002`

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

### Chunk 2: `chunk-a5ca47c597d0-00002-of-00002`

## `sources/binutils-gdb/ld/ldlang.c`

- **Purpose:** This chunk is a dense middle/end slice of `ldlang.c` that wires linker-script constructs into ld’s internal statement graph and late link pipeline. Visible areas include reloc/assignment statement creation, output section region selection, PHDR emission, overlay handling, ELF version-script matching/registration, memory-region evaluation, dynamic symbol list construction, feature parsing, memory-usage reporting, and the “GNU object-only section” extraction/re-emission path.

- **Important symbols and configuration:**
  - Statement builders: `lang_add_reloc`, `lang_add_assignment`, `lang_add_attribute`, `lang_add_insert`, `lang_enter_group` / `lang_leave_group`, `lang_enter_lib` / `lang_leave_lib`.
  - Section/region resolution: `lang_get_regions`, `lang_leave_output_section_statement`, `lang_add_output_format`.
  - PHDR support: `lang_new_phdr`, `lang_record_phdrs`; uses `lang_phdr_list`, section `phdrs` lists, and `bfd_record_phdr`.
  - Overlay state is global/static: `overlay_vma`, `overlay_subalign`, `overlay_max`, `overlay_list`; manipulated by `lang_enter_overlay`, `lang_enter_overlay_section`, `lang_leave_overlay_section`, `lang_leave_overlay`.
  - ELF versioning: `lang_vers_match`, `lang_new_vers_pattern`, `lang_new_vers_node`, `lang_register_vers_node`, `lang_add_vers_depend`, `lang_do_version_exports_section`, plus helper hashing/finalization for literal-vs-glob patterns.
  - Memory regions and features: `lang_do_memory_regions`, `lang_ld_feature`, `lang_print_memory_usage`.
  - Dynamic export helpers: `lang_append_dynamic_list`, `lang_append_dynamic_list_cpp_typeinfo`, `lang_append_dynamic_list_cpp_new`.
  - Object-only machinery: `cmdline_*` list helpers, `setup_section`, `copy_section`, `cmdline_add_object_only_section`, `cmdline_emit_object_only_section`, `cmdline_check_object_only_section`, `cmdline_remove_object_only_files`.
  - Config toggles visible here: `command_line.endian`, `command_line.version_exports_section`, `command_line.check_section_addresses`, `config.sane_expr`, `config.emitting_gnu_object_only`, `config.plugin_save_temps`, `input_flags.whole_archive`, `link_info.notice_all`.

- **Dependencies visible in the chunk:**
  - Heavy reliance on BFD and ELF-facing APIs: `bfd_record_phdr`, section/symbol copying, relocation canonicalization/finalization, archive member metadata, LTO type checks, object-only section extraction.
  - Uses linker-global state and other subsystems not shown here: `link_info`, `statement_list`, `lang_os_list`, `current_section`, `lang_memory_region_list`, `ldemul_*`, `ldexp_*`, `lang_*` pipeline stages.
  - Uses demangling and glob matching for version scripts: `bfd_demangle`, `cplus_demangle_set_style`, `fnmatch`.
  - Temporary-file and OS calls: `mkstemp`/`mktemp`, `open`, `read`, `fstat`, `unlink`, `rename`.

- **Integration role:**
  - Script parsing side: turns parsed linker-script constructs into internal statement nodes and per-section metadata.
  - Allocation/output side: records PHDRs, applies overlay semantics, evaluates memory-region expressions, and reports region usage.
  - ELF symbol-version side: normalizes version patterns into literal hash tables plus wildcard chains for fast lookup and duplicate checking.
  - Relocatable/LTO side: preserves or reconstructs non-IR “object-only” payloads by emitting a temporary object, embedding it in a special section, or extracting/reloading it during mixed-object handling.

- **Risks and edge cases:**
  - Global mutable overlay state makes nesting impossible and ordering-sensitive; correctness depends on parser discipline.
  - `lang_record_phdrs` inherits prior PHDR assignments for orphan/unassigned sections, which is subtle and order-dependent.
  - Version matching mixes demangled C/C++/Java names and wildcard/literal paths; duplicate detection is nontrivial and easy to regress.
  - Object-only handling is multi-pass and file-system dependent; failures are often fatal, and temporary-file behavior has platform-specific branches.
  - `mktemp` fallback is weaker than `mkstemp`.
  - Archive-member ordering logic in `cmdline_object_only_list_append` assumes grouping by archive filename and member `origin`.
  - Many paths abort/fatal on invariant breaks rather than recovering, so bad state tends to terminate the link.

- **Study notes:**
  - Read the overlay functions as one unit: they emulate `OVERLAY` by giving sections a shared VMA, computing max size, then assigning LMAs/regions after all members are known.
  - The version-script implementation is worth tracing in two phases: pattern creation (`lang_new_vers_pattern`) and finalization/lookup (`lang_finalize_version_expr_head`, `lang_vers_match`).
  - The object-only feature is effectively a mini relink: emit temporary object-only output, read it back into memory, then splice it into the final output as `GNU_OBJECT_ONLY_SECTION_NAME`.
  - `lang_do_memory_regions(false/true)` is explicitly a two-pass evaluation hook so symbol references can be introduced before final validation.
