# Research: sources/gcc/gcc/plugin.cc

## Purpose
`plugin.cc` is the runtime implementation of GCC's in-process plugin system. It owns plugin discovery from command-line options, plugin metadata storage, callback registration, dynamic event allocation, shared-library loading, callback dispatch, and final teardown.

## Important APIs/data structures
- `plugin_event_name_init`, `plugin_event_name`, `event_last`, `event_horizon`, and `event_tab` define the event namespace and support dynamic event-name lookup.
- `plugin_name_args_tab` is the central hash table of requested plugins built from `-fplugin=` and `-fplugin-arg-...` options.
- `callback_info` is the per-event linked-list node storing `plugin_name`, `plugin_callback_func`, `user_data`, and `next`.
- `plugin_callbacks_init` and `plugin_callbacks` map each event id to its callback list.
- `add_new_plugin`, `parse_plugin_arg_opt`, `register_callback`, `unregister_callback`, `get_named_event_id`, `invoke_plugin_callbacks_full`, `initialize_plugins`, and `finalize_plugins` are the operational entry points.
- `try_init_one_plugin` has separate Windows and POSIX implementations using `LoadLibrary`/`GetProcAddress` or `dlopen`/`dlsym`.

## Control flow
- `add_new_plugin` normalizes a plugin name, expands short names through `default_plugin_dir_name()`, rejects conflicting duplicate paths, and inserts a `plugin_name_args` record into `plugin_name_args_tab`.
- `parse_plugin_arg_opt` parses `<plugin>-<key>[=<value>]`, finds the already-declared plugin entry, and appends a `plugin_argument` record.
- `get_named_event_id` lazily constructs the event-name hash table from `plugin.def`, returns existing ids, and grows the event arrays when a plugin requests a new dynamic event.
- `register_callback` handles several pseudo-events specially:
  - `PLUGIN_PASS_MANAGER_SETUP` calls `register_pass`.
  - `PLUGIN_INFO` stores version/help text.
  - `PLUGIN_REGISTER_GGC_ROOTS` calls `ggc_register_root_tab`.
  - All other built-in and dynamic events append a `callback_info` node.
- `initialize_plugins` traverses the requested-plugin table and calls `try_init_one_plugin` for each entry. Failed initializations are removed from the table.
- `invoke_plugin_callbacks_full` dispatches the linked list for a concrete event under `TV_PLUGIN_RUN`, returning `PLUGEVT_NO_CALLBACK` when the list is empty.
- `finalize_plugins` deletes the plugin table structure after compilation, but intentionally does not free all plugin-owned strings because plugin code may still reference them.

## Dependencies
- Depends directly on [`plugin.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/plugin.h), which provides the public API and event enum.
- Uses `plugin.def` twice indirectly: once in `plugin.h` for the enum and once here for the string table. Their order must stay synchronized.
- Relies on GCC infrastructure from headers such as `tree-pass.h`, `diagnostic-core.h`, `intl.h`, `options.h`, `flags.h`, and `system.h`.
- Under `ENABLE_PLUGIN`, depends on `plugin-version.h` and platform loader APIs (`windows.h` or `<dlfcn.h>` via `system.h`).

## Integration points
- Command-line handling flows through `add_new_plugin` and `parse_plugin_arg_opt`.
- Pass manager integration happens through the `PLUGIN_PASS_MANAGER_SETUP` pseudo-event and `register_pass`.
- GC integration happens through `PLUGIN_REGISTER_GGC_ROOTS`.
- Diagnostic and user-facing integration is provided by `print_plugins_versions`, `print_plugins_help`, `dump_active_plugins`, and `warn_if_plugins`.
- Other GCC subsystems call `invoke_plugin_callbacks()` through the inline wrapper in `plugin.h`; this file supplies the full dispatcher.

## Risks
- `plugin.def`, the event string table, and the `switch` statements in `register_callback` and `invoke_plugin_callbacks_full` must stay aligned. The comment in `plugin.def` explicitly warns about this.
- Dynamic event growth invalidates pointers into `plugin_event_name`; the code compensates by deleting and rebuilding `event_tab`, so callers must not retain raw pointers into the old table.
- The implementation intentionally leaks loaded shared-library handles to keep plugins resident for the whole compiler run. That is correct for lifetime, but it makes unloading-related bugs hard to test.
- `finalize_plugins` only deletes `plugin_name_args` objects, not every nested allocation. That preserves plugin-visible data but leaves ownership subtle.
- The null-callback check only applies to normal callback events. Pseudo-events depend on callers supplying the right `user_data` type without static type safety.

## Test/build signals
- Build-time signal is strong: mismatches between `plugin.def`, callback switches, and event strings will surface as compile-time or runtime inconsistencies in core plugin handling.
- The file is instrumented with `timevar_push/pop` and dump/print helpers, indicating it is expected to be debugged through compiler diagnostics rather than standalone tests.
- No standalone test harness appears in this file. Validation signals are plugin initialization success/failure, callback invocation behavior, and `--help`/`--version` plugin output paths.
