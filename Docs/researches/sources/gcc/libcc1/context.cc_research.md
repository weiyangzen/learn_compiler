# Research: sources/gcc/libcc1/context.cc

## Purpose
This file implements generic plugin-side state shared by the C and C++ libcc1 plugins. It creates the global `plugin_context`, performs the initial handshake with the GDB-side library, manages filename interning and source locations, and registers GC marking hooks for trees preserved across RPC activity.

## Important APIs/Data Structures
- Global plugin symbols: `plugin_is_GPL_compatible` and `cc1_plugin::current_context`.
- `plugin_context::get_location_t` and `intern_filename` translate remote filename/line metadata into GCC line-map locations.
- `plugin_context::mark` marks preserved trees and decl-address mappings during GCC GC.
- `generic_plugin_init(plugin_name_args *, unsigned int version)` performs FD extraction, handshake, GC registration, and lang-hook override.
- Helper hook `plugin_print_error_function` suppresses wrapper-function diagnostics.

## Control Flow
1. `generic_plugin_init` scans plugin arguments for `fd=...` and aborts via `fatal_error` if the transport FD is missing or malformed.
2. It constructs `current_context`, then performs a handshake by requiring `'H'` and unmarshalling a protocol version.
3. Version mismatch or transport failure aborts plugin startup immediately.
4. On success, it registers a GCC GC marking callback and overrides `lang_hooks.print_error_function`.
5. During later RPC-driven compilation, `get_location_t` and `mark` are used by front-end specific code to create stable source locations and retain live trees.

## Dependencies
- Pulls in GCC plugin headers, GC infrastructure, diagnostics, line-map support, and lang hooks.
- Depends on `context.hh` for `plugin_context` layout and `marshall.hh` for handshake unmarshalling.
- Requires the generated `cc1plugin-config.h` plus GCC’s `config.h`.

## Integration Points
- Called by `plugin_init` in both `libcc1plugin.cc` and `libcp1plugin.cc`.
- Supplies the shared `current_context` used by RPC callbacks, address rewriting, and front-end oracles.
- Its filename cache and GC marking behavior support all plugin-created declarations and expressions.

## Risks
- The plugin keeps interned filenames for the duration of compilation and intentionally never frees them.
- Handshake failures are fatal and occur before any richer recovery path exists.
- Global `current_context` means the implementation assumes one active libcc1 plugin context per compilation process.

## Test/Build Signals
- Build signal: this file must compile against GCC’s internal plugin ABI, which is sensitive to version drift.
- Startup signal: if handshake or `fd` parsing fails, libcc1-based expression compilation will fail immediately.
- GC-related regressions would surface under repeated remote type/expression construction, especially in C++ user-expression flows.
