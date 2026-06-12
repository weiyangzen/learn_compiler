# Research: sources/gcc/gcc/diagnostic-global-context.cc

## Purpose
`diagnostic-global-context.cc` implements the language-independent diagnostic routines that implicitly target GCC's singleton diagnostics context. It is the concrete backend for the APIs declared in `diagnostic-core.h`.

## Important APIs/data structures
- Global context objects:
  - file-local `static diagnostics::context global_diagnostic_context`
  - exported pointer `diagnostics::context *global_dc`
- Generic emission helpers:
  - `emit_diagnostic` overloads
  - `emit_diagnostic_valist`
  - `emit_diagnostic_valist_meta`
- Severity-specific wrappers:
  - `warning*`, `pedwarn*`, `permerror*`
  - `error*`, `sorry*`, `fatal_error`
  - `internal_error`, `internal_error_no_backtrace`
  - `inform*`, `verbatim`, `seen_error`, `fnotice`
- RAII helper implementations:
  - `auto_diagnostic_group`
  - `auto_diagnostic_nesting_level`
- Logging integration helpers:
  - `diagnostics::logging::log_function_params`
  - `diagnostics::logging::auto_inc_depth`

## Control flow
- Each wrapper follows a consistent pattern:
  - fetch the optional logger from `global_dc`,
  - log the call parameters,
  - create an `auto_diagnostic_group` when grouping is desired,
  - build a `rich_location` when only a `location_t` was supplied,
  - start a `va_list`,
  - delegate to `global_dc->diagnostic_impl` or `diagnostic_n_impl`,
  - end the varargs and optionally log boolean return values.
- Severity is carried by `diagnostics::kind` values rather than by separate output paths.
- `fatal_error`, `internal_error`, and `internal_error_no_backtrace` always end in `gcc_unreachable()`, expressing that control should not return after emission.
- `seen_error` reduces global state to a simple predicate over error/sorry counters.
- `fnotice` is a special bypass path: it prints translated text directly to a `FILE *`, but suppresses stderr output when machine-readable diagnostics on stderr would be corrupted.
- The RAII helper constructors/destructors directly push/pop grouping and nesting on `global_dc`.

## Dependencies
- Includes `diagnostic.h` for the broader diagnostics interface and `diagnostics/sink.h` plus `diagnostics/logging.h` for output/logging support.
- Uses GCC globals such as `line_table`, `input_location`, and gettext `_()`.
- Depends on `diagnostics::context` exposing `diagnostic_impl`, `diagnostic_n_impl`, logger access, and context grouping/nesting operations.

## Integration points
- This file is the implementation behind almost every declaration in `diagnostic-core.h`.
- It couples terse caller-facing APIs to the richer `diagnostics::context` engine, allowing most of GCC to emit diagnostics without owning a context object.
- Logging hooks mean diagnostic emission also integrates with GCC's diagnostics tracing/debugging infrastructure.

## Risks
- The file centralizes a lot of behavior around `global_dc`; any context misconfiguration affects virtually all user-visible diagnostics.
- The wrappers are repetitive by design, so changes in calling convention or grouping policy must be propagated carefully to avoid drift.
- `fnotice` intentionally bypasses structured sinks; using it on stderr in the wrong mode would corrupt machine-readable output, which is why it guards that case.
- Non-returning severities rely on `gcc_unreachable()` after emission; incorrect control-flow assumptions here would be severe.

## Test/build signals
- Extensive parameter logging and explicit return logging indicate diagnostics behavior is expected to be inspectable in logging-enabled builds.
- No dedicated unit tests appear in this file; validation comes from compiler diagnostics behavior, logging traces, and correct interaction with `diagnostics::context`.
- Assertions guard `rich_location *` overloads, catching null misuse in checking builds.
