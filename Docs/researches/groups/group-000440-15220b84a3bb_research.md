## `sources/binutils-gdb/gold/output.h`

- **Purpose:** Core output-side linker model for gold. It defines the mapped output file abstraction (`Output_file`), the generic “thing written to the output” contract (`Output_data`), concrete section/data helpers, relocation container templates, GOT/dynamic table builders, output sections/segments, and incremental-link fill/checkpoint machinery.
- **Important symbols/configuration:**
  - `Output_file` wraps mmap/anonymous backing, resize/open/close, and direct byte access via `get_output_view`.
  - `Output_data` is the base lifecycle object: address/offset/size validity, `finalize_data_size`, TLS hooks, mapfile printing, and the global `allocated_sizes_are_fixed` guard used after layout finalization.
  - Header emitters: `Output_section_headers`, `Output_segment_headers`, `Output_file_header`.
  - Section payload helpers: `Output_section_data`, `_build`, `_const`, `_const_buffer`, `_fixed_space`, `_space`, `_zero_fill`, `_strtab`.
  - Relocation model: `Output_reloc<REL/RELA,...>`, `Output_data_reloc_generic`, `Output_data_reloc_base`, `Output_data_reloc`, `Output_relocatable_relocs`.
  - ELF runtime tables: `Output_data_got`, `Output_data_dynamic`, `Output_symtab_xindex`, `Output_data_group`.
  - Layout containers: `Output_section`, nested `Input_section`, `Output_segment`, plus relaxation/index helpers (`Output_section_lookup_maps`, `Output_relaxed_input_section`, `Merge_section_properties`).
- **Dependencies:** Heavy coupling to ELF typing and linker state via `elfcpp.h`, `layout.h`, `mapfile.h`, `reloc-types.h`, and forward-declared `Target`, `Symbol`, `Relobj`, `Stringpool`, `Relocatable_relocs`, `Output_merge_base`. Many APIs assume `parameters->target()` exists indirectly via alignment/fill behavior.
- **Integration role:** This header is the structural backbone between layout, symbol/relocation processing, incremental update support, and final ELF serialization. `Layout` computes placement; `Object::Relocate` and target code consume `Output_section`/`Output_data`; mapfile/debug/incremental code depend on the state and hooks defined here.
- **Risks:** State correctness is assertion-driven. Many methods require exact sequencing (`set_address` once, `finalize_data_size` after layout, `offset()` only when valid). The relocation templates encode many modes with bitfields/union tags, so misuse can silently corrupt emitted REL/RELA sections. Incremental-link checkpoint/free-list/relaxation paths are complex and likely fragile. `Output_file` comments explicitly mark file/view operations as thread-unsafe.
- **Study notes:** Read this as contracts, not behavior: most interesting work is in corresponding `.cc` files and target hooks. The key mental model is `Output_section` containing either raw input sections or synthetic `Output_section_data`, with `Output_segment` grouping them for program headers. The nested `Input_section` union is especially important for understanding mixed real/synthetic section layout.

## `sources/binutils-gdb/gold/parameters.cc`

- **Purpose:** Implements the global linker-wide `Parameters` singleton used to publish errors/timer/options/target/static-link mode and to derive incremental-mode and target defaults.
- **Important symbols/configuration:**
  - `static Parameters static_parameters;` plus exported `const Parameters* parameters`.
  - `Set_parameters_target_once : public Once` ensures `Target` is installed exactly once in normal execution.
  - `Parameters::set_options` copies debug flags from string form, derives `incremental_mode_`, and treats `--verbose` as `DEBUG_FILES`.
  - `check_target_endianness()` validates `-EB/-EL` against selected target.
  - `check_rodata_segment()` rejects `-Trodata-segment` without `--rosegment` unless target isolates executable instructions.
  - `parameters_force_valid_target()` chooses target from `--oformat`, then `-m`, then configured defaults/macros (`GOLD_DEFAULT_*`).
- **Dependencies:** `gold.h` for assertions/diagnostics, `debug.h` for debug flag conversion, `options.h` for option enums, `target.h` and `target-select.h` for target selection and default-target installation.
- **Integration role:** Centralizes early process-wide state. Code throughout gold reads `parameters->options()`, `parameters->target()`, and debug settings without carrying those objects through call chains. Plugin code and output-layout code both rely on target validity and option-derived mode here.
- **Risks:** Global mutable state plus “set once” semantics makes tests/order-of-initialization sensitive; `clear_target()` explicitly exists to recover only in tests. Some accessors assert validity instead of handling unset state. `parameters_force_valid_target()` has fallback logic that depends on configure-time macros, so unsupported size/endianness combinations fail late.
- **Study notes:** The main behavior to retain is that `Parameters` is both a cache and a policy gate: option parsing feeds it first, target discovery may happen later, and incremental mode can be downgraded from AUTO/FULL logic through `set_incremental_full()`.

## `sources/binutils-gdb/gold/parameters.h`

- **Purpose:** Declares the `Parameters` API and the global `parameters` pointer used across the linker.
- **Important symbols/configuration:**
  - `Parameters` stores `Errors*`, `Timer*`, `const General_options*`, `Target*`, static-link state, cached debug flags, incremental mode, and the once-runner pointer.
  - Inline helpers gate access: `options_valid()`, `target_valid()`, `sized_target<size,big_endian>()`, `doing_static_link()`, `debug()`.
  - `Target_size_endianness` packs architecture width/endian into a small enum for dispatch.
  - Free functions (`set_parameters_*`, `parameters_force_valid_target`, `parameters_clear_target`) expose the singleton mutation API without exporting the mutable instance itself.
  - `is_debugging_enabled(type)` is a very common convenience wrapper over cached debug bits.
- **Dependencies:** Only forward declarations here; full types come from consumers. It relies on `gold_assert` and debug flag definitions being available where included.
- **Integration role:** This is the stable interface layer for global linker state. Many subsystems can include it without taking the heavier `options.h`/`target.h` dependency transitively.
- **Risks:** The API encodes ordering assumptions through assertions rather than types: callers must not read options/target/static-link status before initialization. The templated `sized_target()` is unchecked beyond the caller-supplied template arguments, so mismatch is UB-style bad cast territory if assertions are disabled.
- **Study notes:** Pair this with `parameters.cc`: the header shows intended usage boundaries, while the `.cc` shows how defaults and validations are applied.

## `sources/binutils-gdb/gold/plugin.cc`

- **Purpose:** Implements gold’s linker-plugin runtime: dynamic loading of plugin DSOs, exported callback table, claimed-file placeholders (`Pluginobj`), replacement-file ingestion, archive rescanning, plugin diagnostics, and section-order/unique-segment plugin APIs.
- **Important symbols/configuration:**
  - Entire feature is gated by `#ifdef ENABLE_PLUGINS`; Windows compatibility shims emulate `dlopen`/`dlsym`.
  - `Plugin::load()` builds the `ld_plugin_tv` transfer vector, including hooks for claim/all-symbols-read/cleanup/new-input, symbol queries, input section inspection, ordering, unique segment mapping, wrap symbols, and linker output mode.
  - `Plugin_manager` owns loaded plugins, object handles, deferred-layout objects, rescannables, undefined-symbol tracking, and replacement-phase orchestration.
  - `Plugin_rescan` and `Plugin_finish` are `Task` objects used to integrate plugin behavior into gold’s workqueue/blocker model.
  - `Plugin_recorder` is a debug facility that logs plugin actions and snapshots replacement files when `DEBUG_PLUGIN` is enabled.
  - `Pluginobj::get_symbol_resolution_info()` computes LTO/plugin resolution states (`LDPR_*`) based on final symbol ownership/visibility.
  - `Sized_pluginobj::do_add_symbols()` synthesizes placeholder ELF symbols from `ld_plugin_symbol` records so claimed IR-like inputs can participate in symbol resolution before replacement objects arrive.
  - Plugin C entrypoints include file/section inspection (`get_input_section_*`), replacement-file injection (`add_input_file`, `add_input_library`), symbol resolution queries (`get_symbols*`), and layout influence (`update_section_order`, `unique_segment_for_sections`).
- **Dependencies:** Uses `parameters`, `options().plugins()`, `Layout`, `Symbol_table`, `Object`/`Relobj`, `Archive`, `Input_group`, `Read_symbols`, `Dirsearch`, `Mapfile`, `Task`/`Workqueue`, and ELF helpers from `elfcpp.h`. It is tightly coupled to plugin API ABI definitions from `plugin-api.h`.
- **Integration role:** This is the bridge between external compiler/LTO plugins and the linker core. It lets plugins claim non-ELF or IR inputs, feed provisional symbol data into resolution, later add replacement ELF objects/libraries, and influence final section/segment layout. It also coordinates rescanning of archives when plugin-added files create new undefined references.
- **Risks:** Concurrency and lifetime are subtle: handle indices are reused as plugin-visible opaque IDs, claim-file state is guarded by a lazily initialized lock, and APIs like section inspection are only valid during claim callbacks. `Pluginobj` stores raw `ld_plugin_symbol*` pointers supplied by the plugin, so plugin-side lifetime must remain valid long enough. Incremental mode explicitly rejects plugin-added files. Many plugin ABI failures degrade to `LDPS_ERR`/`LDPS_BAD_HANDLE` with little recovery.
- **Study notes:** The core workflow is: load plugin -> plugin claims file -> `add_symbols` creates placeholder `Pluginobj` -> normal symbol resolution proceeds -> all-symbols-read hook may add replacement files -> archives/groups may be rescanned -> cleanup at end. The section-order and unique-segment hooks show that plugins can affect not just symbols but final ELF layout policy.

## `sources/binutils-gdb/gold/plugin.h`

- **Purpose:** Declares the plugin subsystem types: `Plugin`, `Plugin_manager`, `Pluginobj`, `Sized_pluginobj`, and the `Plugin_hook` task.
- **Important symbols/configuration:**
  - `Plugin` holds the DSO handle, plugin options, and registered hook function pointers.
  - `Plugin_manager` is the stateful coordinator: plugin list, handle-indexed object table, deferred layout list, rescannables, undefined symbols, replacement-phase flags, workqueue/task context, extra library search path, lazy lock, defsym tracking, and optional recorder.
  - `Pluginobj` extends `Object` to represent a plugin-claimed input with externally supplied symbol metadata (`nsyms_`, `syms_`, `symbols_`) and COMDAT retention memoization.
  - `Sized_pluginobj<size,big_endian>` provides target-sized overrides required by `Object`, though many section-oriented methods are intentionally unsupported for plugin placeholders.
  - `Plugin_hook` is the workqueue task that triggers the “all symbols read” event and queues `Plugin_finish`.
- **Dependencies:** Pulls in `object.h`, `plugin-api.h`, and `workqueue.h`; forward-declares most linker subsystems to keep header weight manageable.
- **Integration role:** Establishes the public internal interface used by option parsing, read-symbol tasks, archive handling, and final cleanup. Other subsystems interact through `Plugin_manager` rather than directly through plugin ABI details.
- **Risks:** This interface exposes several phase-sensitive methods (`claim_file`, `get_input_file`, `release_input_file`, `add_input_file`) whose correctness depends on sequencing maintained elsewhere. `Pluginobj::elfsize()`/`is_big_endian()` and many `Sized_pluginobj` section methods are declared but effectively invalid for placeholder objects, so accidental generic use is hazardous.
- **Study notes:** Read this header to understand ownership and phases. The `Plugin_manager` field list is especially helpful for reconstructing runtime flow from the implementation.

## `sources/binutils-gdb/gold/po/POTFILES.in`

- **Purpose:** gettext input manifest listing gold source files whose translatable strings should be extracted into the POT catalog.
- **Important symbols/configuration:** Plain path list; includes the files in this work item (`output.h`, `parameters.cc/.h`, `plugin.cc/.h`) among many others. No code, but it is build/localization configuration.
- **Dependencies:** Consumed by gettext/po tooling rather than the linker binary itself. It implicitly depends on `_()`-wrapped strings being present in the listed files.
- **Integration role:** Keeps message extraction in sync with source layout so diagnostics/help/mapfile labels added in these files enter translation workflows.
- **Risks:** If a source file with translatable strings is omitted, messages stop appearing in catalogs. If stale paths remain, tooling may warn or fail depending on build setup.
- **Study notes:** Useful when touching user-facing strings in gold: check whether the file is already listed here before expecting localization extraction to pick changes up.
