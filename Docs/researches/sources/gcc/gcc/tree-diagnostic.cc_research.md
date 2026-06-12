# Research: sources/gcc/gcc/tree-diagnostic.cc

## Purpose
This file is the core compiler-side diagnostics initializer for tree/GIMPLE-based GCC front ends. It sets default text formatting behavior, installs tree-aware `%` format decoding, reconstructs inlining location stacks for richer diagnostics, and wires in compiler-specific client-data hooks and sink extensions.

## Important APIs/Data Structures
- `diagnostic_report_current_function` emits module/function context through `lang_hooks.print_error_function`.
- `default_tree_diagnostic_text_starter` sets the text sink prefix after reporting current function context.
- `default_tree_printer` is the tree-aware format decoder for `%E`, `%D`, `%F`, and `%T`.
- `set_inlining_locations` fills `diagnostic_info::m_iinfo` fields:
  - `m_ilocs` for the inlining stack
  - `m_ao` for abstract origin
  - `m_allsyslocs` for `-Wno-system-headers` decisions
- `tree_diagnostics_defaults` is the top-level initializer for a `diagnostics::context`.

## Control Flow
- A compiler context calls `tree_diagnostics_defaults`.
- The function installs text starter/finalizer callbacks, the tree format decoder, the inlining-location callback, compiler data hooks, and the compiler sink extension factory singleton.
- During emission, `default_tree_diagnostic_text_starter` reports current function context before prefix construction.
- When diagnostic formatting encounters tree-specific specifiers, `default_tree_printer` either prints declarations using language hooks or falls back to `dump_generic_node`.
- Before final rendering, `set_inlining_locations` walks `LOCATION_BLOCK` and `BLOCK_ABSTRACT_ORIGIN` chains to build the inlining stack and to classify diagnostics as wholly in system headers or not.

## Dependencies
- Generic diagnostics: `diagnostic.h`, `diagnostics/text-sink.h`, `diagnostics/client-data-hooks.h`.
- Tree/GIMPLE printers: `tree-pretty-print.h`, `gimple-pretty-print.h`.
- Language hooks and i18n: `langhooks.h`, `intl.h`.
- Compiler-specific extensions/hooks: `tree-diagnostic.h`, `tree-diagnostic-sink-extensions.h`.

## Integration Points
- Consumes `make_compiler_data_hooks()` from `tree-diagnostic-client-data-hooks.cc`.
- Publishes `default_tree_printer` and `tree_diagnostics_defaults` declared in `tree-diagnostic.h`.
- Enables CFG sink extensions by setting `gcc_extension_factory::singleton` to a `compiler_extension_factory`.
- Uses the language hooks for printable declaration names and function-context output, making it a shared diagnostics path for multiple GCC front ends.

## Risks
- `default_tree_printer` only handles a constrained subset of format flags; unsupported precision/width/hash combinations intentionally fall through, so callers must use the right specifiers.
- Inlining stack reconstruction depends on block metadata being intact. If blocks lose `BLOCK_ABSTRACT_ORIGIN` information, diagnostics degrade to simpler source locations.
- System-header suppression logic is subtle: it counts all inlining frames and adjusts for macro expansion. Regressions here change warning visibility rather than causing obvious crashes.
- The factory singleton assignment is process-global and can affect any later sink creation.

## Test/Build Signals
- Build signal: all tree-based diagnostics rely on this file for the default formatter path, so widespread diagnostic-format failures often implicate this setup layer.
- Runtime signal: correct inlining backtraces, current-function banners, and tree-specific `%D/%T/%E/%F` formatting indicate this initializer is active.
- Integration signal: presence of compiler metadata and CFG extensions in SARIF/text output depends on `tree_diagnostics_defaults` installing both hooks and extension factory state.
