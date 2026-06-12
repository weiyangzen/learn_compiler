# Research: sources/gcc/gcc/diagnostic-core.h

## Purpose
`diagnostic-core.h` is the thin declaration layer for GCC's most commonly used diagnostic-emission functions. It exposes a global-context-based API for warnings, errors, notes, ICEs, and related helpers without requiring callers to manipulate `diagnostics::context` objects directly.

## Important APIs/data structures
- RAII helpers:
  - `auto_diagnostic_group`
  - `auto_diagnostic_nesting_level`
- Global state declarations:
  - `extern const char *progname`
  - `extern const char *trim_filename (const char *)`
- Diagnostic emission API families:
  - warning functions: `warning`, `warning_at`, `warning_n`, `warning_meta`
  - error functions: `error`, `error_at`, `error_n`, `error_meta`, `fatal_error`
  - compatibility/severity variants: `pedwarn`, `permerror`, `permerror_opt`, `sorry`
  - notes/output helpers: `inform`, `inform_n`, `verbatim`, `emit_diagnostic`, `emit_diagnostic_valist`, `emit_diagnostic_valist_meta`, `seen_error`, `fnotice`
- Format-checking macros:
  - `GCC_DIAG_STYLE`
  - `ATTRIBUTE_GCC_DIAG`
  - conditional integration with GCC version/checking-mode logic

## Control flow
- This header does not implement behavior, but its declarations imply a shared control model: callers invoke simple wrappers, and the implementation emits through `global_dc`.
- The RAII classes define grouping and nesting lifetimes via constructors/destructors, making grouping control lexical rather than manual.
- The `emit_diagnostic*` functions expose lower-level generic entry points, while `warning`/`error`/`inform` are convenience wrappers over those paths.

## Dependencies
- Includes `bversion.h`, `diagnostics/kinds.h`, and `diagnostics/option-id.h`.
- Relies on surrounding GCC types such as `location_t`, `rich_location`, and `va_list`.
- Uses GCC custom format-checking attributes instead of plain `printf` attributes because front ends extend the diagnostic format language.

## Integration points
- The declarations are implemented in `diagnostic-global-context.cc`.
- `diagnostic.h` includes this header, making it the low-level core under the broader diagnostics API surface.
- Option IDs from `options.h` flow through these APIs so warning classification and `-W...` policy can be enforced centrally.

## Risks
- Because everything is global-context based, misuse in code that expects per-context isolation would be hard to reason about.
- The custom format attribute machinery depends on compiler/build configuration and can diverge from normal `printf` expectations.
- Severity variants (`pedwarn`, `permerror`, `sorry`, `fatal_error`, `internal_error`) are semantically distinct; using the wrong one changes compiler continuation behavior.

## Test/build signals
- The header is heavily annotated for compile-time format checking, which is one of its main correctness mechanisms.
- No local runtime tests exist here; validation comes from successful compilation of callers and behavior of the implementation in `diagnostic-global-context.cc`.
