# Research: sources/binutils-gdb/gold/plugin.cc

Source group: `group-000440-15220b84a3bb`
Grouped report: `Docs/researches/groups/group-000440-15220b84a3bb_research.md`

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
