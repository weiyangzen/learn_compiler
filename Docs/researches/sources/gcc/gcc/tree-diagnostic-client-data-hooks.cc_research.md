# Research: sources/gcc/gcc/tree-diagnostic-client-data-hooks.cc

## Purpose
This file provides the compiler-specific implementation of `diagnostics::client_data_hooks`. It supplies diagnostic contexts with GCC-aware version data, plugin enumeration, logical-location mapping from `tree` nodes, source-language identification, and optional SARIF invocation metadata such as time reports.

## Important APIs/Data Structures
- `compiler_diagnostic_client_plugin_info` adapts `plugin_name_args` into the `diagnostics::client_plugin_info` interface.
- `compiler_version_info` subclasses `diagnostics::client_version_info` to expose tool name, full version string, GCC version URL, and plugin enumeration.
- `compiler_data_hooks` subclasses `diagnostics::client_data_hooks` and owns:
  - `compiler_version_info m_version_info`
  - `tree_logical_location_manager m_logical_location_manager`
- `make_compiler_data_hooks()` is the file-local factory exported to the rest of the compiler diagnostics setup.

## Control Flow
- A diagnostic context calls `make_compiler_data_hooks()` and stores the returned object.
- Version queries route to `compiler_version_info`, which pulls the tool name from `lang_hooks`, version text from GCC globals, and plugin data from `for_each_plugin`.
- Logical-location queries map `current_function_decl` into a logical-location key via `tree_logical_location_manager`.
- When SARIF output is being built, `add_sarif_invocation_properties` checks `g_timer`, serializes it to JSON, inserts it under `gcc/timeReport`, then deletes the global timer to suppress a later stderr time report.

## Dependencies
- Diagnostics interfaces: `diagnostics/client-data-hooks.h`, `diagnostics/sarif-sink.h`.
- Tree/logical-location support: `tree.h`, `tree-logical-location.h`.
- Front-end/language hooks: `langhooks.h`.
- Plugin enumeration: `plugin.h`.
- Timing data: `timevar.h`.
- GCC version globals and target naming: `version.h`, `TARGET_NAME`.

## Integration Points
- `tree_diagnostics_defaults` from `tree-diagnostic.cc` installs these hooks into the active `diagnostics::context`.
- Plugin metadata becomes part of emitted diagnostic metadata through the `client_version_info` visitor interface.
- SARIF invocation objects gain GCC-specific properties without the generic diagnostics layer needing tree/plugin/timevar knowledge.

## Risks
- `get_current_logical_location` depends on `current_function_decl`; diagnostics issued outside a function context may resolve to a weaker or empty location identity depending on manager behavior.
- `add_sarif_invocation_properties` mutates global state by deleting `g_timer`. That is intentional, but it creates ordering sensitivity if other subsystems still expect the timer later in the compile.
- Tool/version strings are assembled from multiple globals and hooks, so changes in GCC version branding or plugin metadata formats can alter downstream SARIF consumers.

## Test/Build Signals
- Build signal: successful linking of `make_compiler_data_hooks()` confirms the diagnostics setup path can obtain compiler-specific hooks.
- Runtime signal: SARIF output containing `gcc/timeReport`, plugin lists, and GCC version URLs indicates this file’s hooks are active.
- Behavioral signal: diagnostics should report logical locations in terms of tree-based function context rather than generic file-only locations when these hooks are installed.
