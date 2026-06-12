# Research: sources/gcc/gcc/analyzer/analyzer-logging.h

## Purpose
This header defines the analyzer logging abstraction and its RAII helpers. It standardizes how analyzer code emits nested debug traces without forcing every caller to manually manage indentation or logger lifetimes.

## Important APIs/Data Structures
- `class logger`: formatted line-oriented logger with indentation and a cloned `pretty_printer`.
- `class log_scope`: RAII scope tracer that logs function/scope entry and exit and holds a logger reference while active.
- `class log_nesting_level`: RAII indentation helper for arbitrary nested logging blocks.
- `class log_user`: nullable logger holder with convenience forwarding methods.
- Macros:
  - `LOG_SCOPE`
  - `LOG_FUNC`
  - `LOG_FUNC_1` through `LOG_FUNC_4`

## Control Flow
- Inline constructors/destructors handle the common path:
  - `log_scope` increments the logger refcount, enters scope, then exits and decrefs on destruction.
  - `log_nesting_level` prints a heading line, increments indentation, then decrements on destruction.
  - `log_user` forwarding methods become no-ops when no logger is attached.

## Dependencies
- Depends on GCC diagnostics core types and `pretty_printer`.
- Forward-declares `text_art::canvas` for `logger::log_canvas`.
- Uses GCC diagnostic-format attributes to keep formatted calls checked by the compiler.

## Integration Points
- Included by most analyzer subsystems that want structured traces.
- The logging macros are designed to be dropped into function bodies with minimal ceremony.
- `log_user` is the standard embedding type for contexts that may or may not carry logging.

## Risks
- The API exposes raw `logger *`, so ownership discipline still relies on callers following the provided helpers.
- Macro-based scope names depend on `__PRETTY_FUNCTION__` or `__func__`, which is convenient but can produce verbose or unstable log text.
- `log_canvas` is declared here but not implemented in this file set, so consumers need the broader analyzer/text-art implementation context.

## Test/Build Signals
- Header-only inline behavior makes misuse visible quickly in compiler warnings and runtime logs.
- Format attributes help catch logging callsite mistakes during builds.
