## `sources/binutils-gdb/gdb/macrotab.c`
- Purpose: implements GDB’s per-compilation-unit macro database, including include-tree tracking, macro definition lifetime/scope, lookup, iteration, and special macro fixups (`__FILE__`, `__LINE__`).
- Important symbols: `struct macro_table` owns allocation strategy (`obstack`, `gdb::bcache`), source tree root, `compunit_symtab`, redefinition policy, and a `splay_tree definitions`; `struct macro_key` indexes definitions by macro name plus logical source position.
- Core logic: `compare_locations` orders positions across nested includes as if source were fully preprocessed; `find_definition` uses exact/predecessor splay-tree lookup plus end-scope checks; `macro_define_internal` inserts scoped definitions; `macro_undef` either removes same-point definitions or sets scope end.
- Dependencies: `splay-tree.h` for ordered storage, `bcache.h`/`gdb_obstack.h` for memory sharing, `complaints.h` for bad debug-info diagnostics, `macroexp.h` for `macro_stringify`, `pathstuff.h`/`filenames.h`/`symtab.h` for source path resolution.
- Integration role: this is the backing store used by GDB macro expansion / lookup features when consuming DWARF macro info; `macro_source_fullname` ties macro filenames to compilation directory from `compunit_symtab`.
- Risks: obstack/bcache-backed deletions intentionally leak; `check_for_redefinition` compares function-like args by pointer identity after caching, which assumes canonical cached strings; `fixup_definition` mutates returned definition objects and reuses one static buffer, so special-macro replacements are transient and not thread-safe.
- Study notes: follow lifecycle from `new_macro_table` → `macro_set_main`/`macro_include` → `macro_define_*`/`macro_undef` → `macro_lookup_definition`; the subtle part is logical ordering across include ancestry, not plain filename/line comparison.

## `sources/binutils-gdb/gdb/macrotab.h`
- Purpose: public interface and data model for macro tables and include-tree source locations.
- Important symbols: opaque `macro_table`; concrete `macro_source_file` include-tree nodes; `macro_definition` storing kind, argc/argv or special-kind discriminator, and replacement text; enums `macro_kind` and `macro_special_kind`.
- API surface: construction/destruction (`new_macro_table`, `free_macro_table`), source tree setup (`macro_set_main`, `macro_include`, `macro_lookup_inclusion`), macro mutation (`macro_define_object`, `macro_define_function`, `macro_define_special`, `macro_undef`), lookup/iteration (`macro_lookup_definition`, `macro_definition_location`, `macro_for_each`, `macro_for_each_in_scope`).
- Dependencies: `gdbsupport/function-view.h` for callback transport; forward declarations for `obstack`, `compunit_symtab`, `gdb::bcache`.
- Integration role: establishes the contract used by macro readers and macro-aware commands; the comments explain why macro locations must preserve include chains instead of collapsing to filename+line.
- Risks: header documents that `free_macro_table` is invalid for obstack/bcache-backed tables; `macro_definition::replacement` for special macros is only valid until next special-macro access; line `-1` is a meaningful “end of file” sentinel for lookups.
- Study notes: the long header comment is architectural context; it explains why `macro_source_file` instances are per-inclusion, not per-physical-file.

## `sources/binutils-gdb/gdb/main.c`
- Purpose: top-level GDB startup/CLI entrypoint logic, from relocation and init-file discovery through option parsing, interpreter setup, batch execution, and the interactive event loop.
- Important symbols: globals `interpreter_p`, `gdb_sysroot`, `gdb_datadir`, `python_libdir`, `batch_flag`, `batch_silent`, `return_child_result`; `gdb_initfile_finder` encapsulates system/home/local init-file lookup; `captured_main_1` is the main startup state machine.
- Core logic: `set_gdb_data_directory` canonicalizes `--data-directory`; `relocate_path`/`relocate_gdb_directory` implement install-tree relocation; `get_init_files`/`get_earlyinit_files` cache init-file discovery; `catch_command_errors` wraps pre-event-loop commands; `execute_cmdargs` replays `-x/-ex/-ix/-iex/-eix/-eiex`.
- Event loop path: `captured_command_loop` enables async top-level commands, asks the interpreter to prep prompts, then runs `start_event_loop`, which repeatedly calls `current_interpreter()->do_one_event()` and recovers from ordinary `gdb_exception`.
- Dependencies: broad integration with interpreters, source loading, auto-load, symbol files, inferior/process attach, CLI output, path/file helpers, localization, signal stack, threading pool sizing, and Windows-specific console handling.
- Integration role: this file coordinates nearly every startup subsystem, including when early init runs versus full init, when auto-load is deferred, and when interpreter/UI objects become authoritative.
- Risks: startup order is fragile by design; many comments note dependence on interpreter/UI availability, `.gdbinit` safety rules, and deferred auto-load to allow local init scripts to adjust source paths; cached init-file locations mean later setting changes do not trigger rediscovery.
- Study notes: read `captured_main_1` as phases: process options, initialize runtime, source early init, load extension languages, resolve inferior args/files, source regular init files, open exec/symbol/core/pid targets, source local init, auto-load objfile scripts, run user commands, then enter interactive mode.

## `sources/binutils-gdb/gdb/main.h`
- Purpose: small public interface for `main.c`.
- Important symbols: `captured_main_args` bundles `argc/argv/interpreter_p`; `gdb_main` is the external entrypoint; exported startup-mode globals include `return_child_result`, `return_child_result_value`, `batch_silent`, `batch_flag`, and `interpreter_p`.
- Dependencies: Windows helpers `windows_get_absolute_argv0` and `windows_initialize_console` are declared here for `main.c`; `set_gdb_data_directory` is also exposed.
- Integration role: provides the minimal ABI between the outer launcher and GDB startup code, plus shared flags other subsystems inspect.
- Risks: global flags are mutable process-wide state; consumers must respect startup ordering.
- Study notes: this header is intentionally thin; most behavior lives in `main.c`.

## `sources/binutils-gdb/gdb/maint-test-options.c`
- Purpose: test driver commands for GDB’s CLI option-processing/completion framework, intentionally isolated from user-facing commands.
- Important symbols: `test_options_opts` models all supported option value kinds; `test_options_option_defs` defines flag/boolean/enum/uinteger/pinteger/string/filename/color options using `gdb::option::*_option_def`; `maintenance_test_options_command_mode` and `maintenance_test_options_completer_mode` exercise `process_options` and `complete_options`.
- Modes covered: `PROCESS_OPTIONS_REQUIRE_DELIMITER`, `PROCESS_OPTIONS_UNKNOWN_IS_ERROR`, and `PROCESS_OPTIONS_UNKNOWN_IS_OPERAND`, mirroring real command families like `print`, `backtrace`, and `compile`.
- Completion support: `maintenance_test_options_command_completion_text` captures whether completion consumed all input and what operand tail remains; `maint show test-options-completion-result` exposes this for tests.
- Dependencies: `cli/cli-option.h` for option definitions/help generation/parsing/completion, `cli/cli-cmds.h` for command registration.
- Integration role: maintenance-only command surface used by tests to verify option semantics and readline completion behavior end-to-end.
- Risks: completion-result state is a single global string, so tests assume serialized use; behavior intentionally prints parsed state rather than performing command actions.
- Study notes: the `INIT_GDB_FILE` block is key: it builds help text from option definitions, registers commands, and wires custom completers.

## `sources/binutils-gdb/gdb/maint-test-settings.c`
- Purpose: maintenance-only testbed for the set/show settings framework.
- Important symbols: a collection of static backing variables for each setting shape (`bool`, `auto_boolean`, integer variants, strings, filenames, enum); `maintenance_show_test_settings_value_cmd` prints raw values.
- Core logic: `INIT_GDB_FILE (maint_test_settings)` creates `maintenance set/show test-settings` prefixes and registers one command per supported setting type via `add_setshow_*_cmd`.
- Dependencies: `cli/cli-cmds.h` and the generic set/show command helpers it exposes.
- Integration role: lets tests validate parser, storage, escaping, optional filename behavior, and enum handling without coupling to unrelated settings.
- Risks: almost no runtime logic; correctness depends on the set/show helper framework rather than local code.
- Study notes: this file is useful as a compact catalog of available `add_setshow_*` helper families.

## `sources/binutils-gdb/gdb/maint.c`
- Purpose: implements GDB’s `maintenance` command family, covering diagnostics, testing hooks, section inspection, profiling/stats, thread-pool tuning, selftests, and maintenance-specific set/show plumbing.
- Important symbols: `bfd_flag_info` drives `maintenance info sections` filtering/printing; `maint_info_sections_opts` uses the option framework; `scoped_command_stats`/`scoped_time_it` implement timing/space/symtab reporting; `update_thread_pool_size` configures `gdb::thread_pool`; `maintenance_selftest_options` exposes `maintenance selftest --verbose`.
- Command families: deliberate fault injection (`dump-me`, `internal-error`, `internal-warning`, `demangler-warning`), symbol/section/debugging helpers (`info sections`, `info target-sections`, `translate-address`, `print architecture`, `statistics`), command deprecation toggles, and per-command measurement settings.
- Dependencies: wide CLI infrastructure (`cli-decode`, `cli-setshow`, `cli-option`), objfiles/BFD/gdbarch, thread pool, selftest registry, runtime clocks, target section tables, demangler/canonicalizer helpers.
- Integration role: central hub for developer-oriented introspection and test hooks; also exports `maint_obj_section_from_bfd_section` and thread/stat utilities used outside the command handlers.
- Risks: some paths are platform-conditional (`profiling`, `dump-me`, thread timing); `maintenance_do_deprecate` mutates live command metadata and is explicitly for testing; `scoped_time_it` computes CPU percentage as `user+sys / wall`, so zero wall-time would be problematic if ever reached.
- Study notes: split reading into command registration in `INIT_GDB_FILE` versus reusable helpers above it; the option-framework usage for `maintenance info sections` and `maintenance selftest` is representative modern code amid older command code.

## `sources/binutils-gdb/gdb/maint.h`
- Purpose: declarations for maintenance utilities shared outside `maint.c`.
- Important symbols: setters `set_per_command_time`, `set_per_command_space`; `update_thread_pool_size`; RAII classes `scoped_command_stats` and `scoped_time_it`; `per_command_time`; `maint_obj_section_from_bfd_section`.
- Dependencies: `gdbsupport/run-time-clock.h`, `<chrono>`, forward declarations for `obj_section`/`objfile`.
- Integration role: gives other subsystems access to runtime-stat collection and section-wrapper lookup without exposing command-registration details.
- Risks: `scoped_command_stats` behavior depends on global toggles sampled at construction; callers should understand destructor-side logging.
- Study notes: pair this with `maint.c` for implementation details of startup/command timing.

## `sources/binutils-gdb/gdb/make-target-delegates.py`
- Purpose: code generator that scans `target.h` and emits `target-delegates-gen.c` with `target_ops` delegators plus `dummy_target` defaults and `debug_target` wrappers.
- Important symbols/config: regexes `TRIGGER`, `ENDER`, `METHOD`, `ARGTYPES`, `TARGET_DEFAULT_PART`, `TARGET_DEBUG_PRINTER`; `Entry` stores parsed signature/default metadata; `scan_target_h`, `parse_argtypes`, `write_delegator`, `write_tdefault`, `write_debugmethod`, `print_class`.
- Core logic: reads `struct target_ops`, strips comments/whitespace, parses `virtual ... TARGET_DEFAULT_* (...)` methods, then emits override declarations and method bodies based on default style (`FUNC`, `RETURN`, `NORETURN`, `IGNORE`).
- Dependencies: local `gdbcopyright`; assumes execution from the directory containing `target.h`; uses Python `re` and typing helpers only.
- Integration role: build-time/source-maintenance tooling to keep generated delegate boilerplate aligned with `target_ops` interface evolution.
- Risks: parsing is regex-based and intentionally narrow; unusual signatures, comments, or formatting in `target.h` can break generation; generator assumes the struct layout and `TARGET_DEFAULT_*` convention remain stable.
- Study notes: the debug-wrapper path is especially informative because it shows how argument printers are derived from types via `munge_type` and `TARGET_DEBUG_PRINTER`.

## `sources/binutils-gdb/gdb/mem-break.c`
- Purpose: generic software-breakpoint insertion/removal/validation by patching target memory when no more specialized target support exists.
- Important symbols: `default_memory_insert_breakpoint`, `default_memory_remove_breakpoint`, `memory_insert_breakpoint`, `memory_remove_breakpoint`, `memory_validate_breakpoint`.
- Core logic: insertion fetches architecture-specific breakpoint bytes with `gdbarch_sw_breakpoint_from_kind`, saves original bytes into `bp_target_info::shadow_contents`, sets `shadow_len`, then writes raw memory; removal restores saved bytes; validation rereads memory with breakpoint masking disabled and checks current contents still match the breakpoint opcode.
- Dependencies: breakpoint core (`breakpoint.h`), target memory APIs (`target_read_memory`, `target_write_raw_memory`), architecture hooks (`gdbarch_*breakpoint*`), scoped restore helpers.
- Integration role: default implementation behind target breakpoint ops; the outer wrappers delegate through architecture-specific hooks, allowing per-arch override.
- Risks: insertion ordering around `shadow_len` is subtle and explicitly guards reinsertion/masking interactions; validation only checks opcode bytes, not broader consistency; stack allocation via `alloca` depends on `bplen` being bounded by `BREAKPOINT_MAX`.
- Study notes: distinguish `gdbarch_sw_breakpoint_from_kind` for write/remove from `gdbarch_breakpoint_from_pc` for validation.

## `sources/binutils-gdb/gdb/memattr.c`
- Purpose: manages memory-region attributes in GDB, including user-defined regions, target-provided maps, CLI commands (`mem`, `info mem`, `enable/disable/delete mem`), and lookup for access policy decisions.
- Important symbols: `user_mem_region_list`, `target_mem_region_list`, active `mem_region_list`, `target_mem_regions_valid`, `inaccessible_by_default`; helpers `require_user_regions`, `require_target_regions`, `create_user_mem_region`, `lookup_mem_region`, `invalidate_target_mem_regions`.
- Core logic: target memory maps are fetched lazily via `target_memory_map()`; any modifying command switches from target-controlled to user-controlled regions, optionally copying the target list first; `lookup_mem_region` returns a real matching region or synthesizes a gap region with either default RAM-like attributes or `mem_attrib::unknown()`.
- CLI behavior: `mem auto` reverts to target-controlled mode; `mem LOW HIGH ...` parses mode/width/cache attributes with alignment checks; enable/disable/delete commands operate by region number and invalidate target dcache.
- Dependencies: target memory-map and cache APIs, CLI command/setshow helpers, `parse_and_eval_address`, `number_or_range_parser`, current inferior arch for display formatting.
- Integration role: provides the policy layer used by memory accesses and memory-map-aware features, bridging target XML maps and user overrides.
- Risks: `lookup_mem_region` linearly scans the active list; overlap checking is local to insertion point and relies on list ordering; `mem_delete` appears to call `erase(it)` after `remove_if`, which erases a single element rather than the whole tail range and may leave stale matches if multiple existed.
- Study notes: understand the dual-source model first: target-supplied map until user edits, then persistent manual copy.

## `sources/binutils-gdb/gdb/memattr.h`
- Purpose: defines memory-region attribute types shared by memory-map parsing and access logic.
- Important symbols: `mem_access_mode` (`MEM_NONE`, `MEM_RW`, `MEM_RO`, `MEM_WO`, `MEM_FLASH`), `mem_access_width`, `mem_attrib` with `unknown()` factory, and `mem_region` with range, enabled state, numbering, and attributes.
- API: `lookup_mem_region` queries effective policy for an address; `invalidate_target_mem_regions` clears cached target maps.
- Integration role: common schema used by CLI memory-region commands, target memory maps, and memory-access enforcement.
- Risks: `hi == 0` means “infinity”; consumers must handle that sentinel consistently.
- Study notes: `mem_region`’s ordering is by `lo` only, matching insertion/sort logic in `memattr.c`.

## `sources/binutils-gdb/gdb/memory-map.c`
- Purpose: parses target-supplied XML memory maps into `std::vector<mem_region>`.
- Build configuration: when `HAVE_LIBEXPAT` is absent, `parse_memory_map` only warns once and returns an empty vector; with Expat, parsing uses GDB’s XML support layer.
- Important symbols: `memory_map_parsing_data`, element callbacks `memory_map_start_memory`, `memory_map_end_memory`, `memory_map_start_property`, `memory_map_end_property`; schema tables `property_attributes`, `memory_children`, `memory_type_enum`, `memory_attributes`, `memory_map_children`, `memory_map_elements`.
- Core logic: each `<memory start= length= type=>` becomes a `mem_region`; `type` maps `ram/rom/flash` to `mem_access_mode`; `<property name="blocksize">` is currently the only interpreted child property and is required for `MEM_FLASH`.
- Dependencies: `memory-map.h`, and under XML-enabled builds `xml-support.h` plus GDB XML parser helpers.
- Integration role: feeds `target_memory_map()` consumers such as `memattr.c`; schema is effectively part of the remote/target protocol contract.
- Risks: unknown properties are only debug-logged; parse errors return an empty vector without throwing; flash sections lacking `blocksize` hard-fail the parse.
- Study notes: the callback tables define the accepted XML grammar more clearly than the function bodies.

## `sources/binutils-gdb/gdb/memory-map.h`
- Purpose: declaration for XML memory-map parsing.
- Important symbol: `parse_memory_map(const char *) -> std::vector<mem_region>`.
- Dependencies: `memattr.h`.
- Integration role: narrow interface between target XML retrieval code and memory-region consumers.
- Risks: comment clarifies failures emit messages and return empty vectors rather than throwing.
- Study notes: this header is intentionally minimal; all interesting behavior is conditional in `memory-map.c`.

## `sources/binutils-gdb/gdb/memrange.c`
- Purpose: small utility implementation for address-range overlap testing and normalization.
- Important symbols: `mem_ranges_overlap`, `mem_range::contains`, `normalize_mem_ranges`.
- Core logic: `normalize_mem_ranges` sorts by start address, then coalesces overlapping or adjacent ranges in-place using two indexes (`a`/`b`).
- Dependencies: `memrange.h`, `<algorithm>`.
- Integration role: reusable helper layer for any subsystem that batches memory address spans.
- Risks: overlap and normalization use `start + len` arithmetic directly, so extreme values rely on `CORE_ADDR`/`int` not overflowing in practice.
- Study notes: normalization treats adjacency as mergeable (`m[b].start <= m[a].start + m[a].length`), not just strict overlap.

## `sources/binutils-gdb/gdb/memrange.h`
- Purpose: defines a lightweight half-open memory range abstraction `[start, start + length)`.
- Important symbols: `struct mem_range` with ordering/equality operators and `contains`; declarations for `mem_ranges_overlap` and `normalize_mem_ranges`.
- Dependencies: uses `CORE_ADDR` and `std::vector<mem_range>` from surrounding GDB headers/context.
- Integration role: generic container type for subsystems that track spans rather than attribute-rich `mem_region`s.
- Risks: `length` is `int`, not `CORE_ADDR`/`ULONGEST`, so very large spans need care.
- Study notes: this is separate from `mem_region`; `mem_region` adds policy metadata and open-ended upper bounds.

## `sources/binutils-gdb/gdb/memtag.c`
- Purpose: generic helper for locating memory-tag sections in core files.
- Important symbols: `get_next_core_memtag_section`.
- Core logic: starting from either the first `"memtag"` section or a caller-supplied current section, iterates same-named sections, checks whether `address` lies in the memory range represented by that section’s VMA and `rawsize`, and returns section/range metadata via `memtag_section_info`.
- Dependencies: `memtag.h`, BFD section APIs (`bfd_get_section_by_name`, `bfd_get_next_section_by_name`, `bfd_section_vma`, `bfd_section_size`).
- Integration role: abstracts the repeated “find relevant memtag dump for this address” logic for corefile memory tagging support.
- Risks: empty range/tag sections only warn and continue; range size comes from `section->rawsize` while tag payload size uses `bfd_section_size`, so callers depend on BFD conventions for memtag sections.
- Study notes: `rawsize` models tagged memory span, not tag-byte count; that distinction matters for interpreting section contents.

## `sources/binutils-gdb/gdb/memtag.h`
- Purpose: declarations for generic memory-tag section lookup.
- Important symbols: `memtag_section_info` with `start_address`, `end_address`, and `asection *memtag_section`; `get_next_core_memtag_section`.
- Dependencies: `bfd.h`.
- Integration role: shared contract for corefile readers that need to translate addresses into memtag sections.
- Risks: API leaves `info` unchanged on failure, so callers must not assume it is reset.
- Study notes: the half-open range semantics `[start_address, end_address)` match the rest of GDB’s memory-range code.
