# Research: sources/gcc/gcc/plugin.h

## Purpose
`plugin.h` is GCC's internal plugin API contract. It defines the built-in event enum, the ABI-facing plugin metadata structures, callback function types, and the public function surface used both by GCC and by plugin shared libraries.

## Important APIs/data structures
- `enum plugin_event` is generated from `plugin.def` and ends with `PLUGIN_EVENT_FIRST_DYNAMIC`.
- `plugin_argument` models one `-fplugin-arg-...` key/value pair.
- `plugin_info` exposes plugin version/help text for user-facing output.
- `plugin_gcc_version` is the version-compatibility structure consumed by plugins.
- `plugin_name_args` carries the plugin basename, full path, argv array, and optional help/version strings.
- `plugin_init_func` and `plugin_callback_func` define the two core plugin ABI function signatures.
- Public APIs include `plugin_default_version_check`, `get_event_last`, `get_named_event_id`, `register_callback`, `unregister_callback`, `default_plugin_dir_name`, `initialize_plugins`, `finalize_plugins`, `for_each_plugin`, and several dump/print helpers.
- The inline `invoke_plugin_callbacks` wrapper guards the full dispatcher behind `ENABLE_PLUGIN` and `flag_plugin_added`.

## Control flow
- This file mostly declares interfaces rather than implementing behavior.
- The one important inline path is `invoke_plugin_callbacks`:
  - if plugins are enabled and at least one plugin was added, it delegates to `invoke_plugin_callbacks_full`;
  - otherwise it returns `PLUGEVT_NO_CALLBACK` immediately.
- Event enumeration is compile-time control flow via inclusion of `plugin.def`.

## Dependencies
- Includes `highlev-plugin-common.h`, which supplies common plugin definitions such as `insert_option`, `PLUGEVT_*` status codes, and cross-language support.
- Forward-declares `attribute_spec`, `scoped_attributes`, and `scoped_attribute_spec` to avoid pulling in all attribute machinery.
- Couples directly to [`plugin.def`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/plugin.def) for event definitions and to [`plugin.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/plugin.cc) for implementation.

## Integration points
- Plugin shared libraries include this header to implement `plugin_init`, declare `plugin_is_GPL_compatible`, compare GCC versions, allocate dynamic events, and register callbacks.
- GCC core includes it to initialize plugin state, dispatch events, expose help/version output, and register plugin-provided attributes or passes.
- The `extern "C"` blocks make the exposed ABI friendlier to C and C++ plugin implementations by reducing name-mangling issues.

## Risks
- ABI sensitivity is high: changing struct layout, callback signatures, or enum ordering can break out-of-tree plugins.
- `register_callback` takes `int event` rather than `plugin_event`, allowing dynamic events but reducing type safety.
- The inline dispatch wrapper can hide plugin activity when `flag_plugin_added` is false even if other state is partially initialized.
- The header mixes public plugin ABI declarations with GCC-internal helper declarations, so accidental API growth here broadens coupling quickly.

## Test/build signals
- Build signal comes from plugin compilation against this header and GCC core compilation against matching implementations in `plugin.cc`.
- Runtime signal is the lightweight fast path in `invoke_plugin_callbacks`, which avoids overhead when no plugins are active.
- No local tests are declared here; stability is signaled indirectly by plugin compatibility and successful callback registration/dispatch.
