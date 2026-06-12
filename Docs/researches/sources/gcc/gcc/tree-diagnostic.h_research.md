# Research: sources/gcc/gcc/tree-diagnostic.h

## Purpose
This header exposes the compiler-side diagnostics API and a few compatibility macros used by GCC’s tree diagnostics path. It also defines `tree_dump_pretty_printer`, a convenience pretty-printer specialized for dump-style output streams.

## Important APIs/Data Structures
- Macros:
  - `diagnostic_abstract_origin(DI)`
  - `diagnostic_last_function(DC)`
  - `diagnostic_last_function_changed(DC, DI)`
  - `diagnostic_set_last_function(DC, DI)`
- Exported functions:
  - `diagnostic_report_current_function(...)`
  - `tree_diagnostics_defaults(...)`
  - `default_tree_printer(...)`
- `tree_dump_pretty_printer : public pretty_printer`
  - Constructor installs `default_tree_printer`
  - Mirrors color settings from `global_dc` when targeting `stderr`
  - Destructor flushes the buffer stream

## Control Flow
- Callers include this header to configure a diagnostics context via `tree_diagnostics_defaults`.
- Dump-style code can stack-allocate `tree_dump_pretty_printer` around a `FILE *`; the constructor wires formatting and output, and the destructor flushes automatically.
- The diagnostic state macros treat auxiliary data slots in diagnostics/context objects as the storage for current abstract-origin and last-reported function tracking.

## Dependencies
- Requires GCC tree and diagnostics types to already be visible to the includer.
- Relies on `global_dc` and `pretty_printer` infrastructure from the diagnostics subsystem.

## Integration Points
- Implementations live in `tree-diagnostic.cc`.
- `tree_dump_pretty_printer` is intended for dump helpers elsewhere in GCC that want tree formatting semantics without redoing printer setup.
- The macros provide legacy-style accessors around generic diagnostics storage, keeping older call sites concise.

## Risks
- The macros are type-unsafe by C++ standards and rely on callers passing the right diagnostic/context object types.
- `tree_dump_pretty_printer` mirrors color from `global_dc`; if the global diagnostics context is uninitialized or configured unexpectedly, dump coloring behavior changes.
- The destructor flush behavior is convenient but means object lifetime controls when output becomes visible.

## Test/Build Signals
- Build signal: successful use of `default_tree_printer` and `tree_diagnostics_defaults` across tree diagnostic call sites confirms the declarations stay synchronized with `tree-diagnostic.cc`.
- Runtime signal: dump printers using this wrapper should format tree nodes the same way as standard diagnostics and colorize `stderr` consistently with global diagnostics settings.
