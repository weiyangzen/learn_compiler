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
