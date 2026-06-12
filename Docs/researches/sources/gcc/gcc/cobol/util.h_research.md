# Research: sources/gcc/gcc/cobol/util.h

## Purpose
`util.h` is the public utility interface for the GCC COBOL front end. It exposes the diagnostics helpers, source-format model, file/line tracking functions, character wrappers, and directive-stack push/pop APIs implemented mainly in `util.cc`, allowing parser, lexer, and other COBOL front-end code to share common state transitions without directly depending on the implementation details.

## Important APIs/data structures
- Diagnostics exports: `cbl_internal_error`, `cbl_err`, and `cbl_errx`.
- Character helpers: `fisdigit`, `fisspace`, `ftolower`, `ftoupper`, and `fisprint`.
- Preprocessor/file tracking APIs: `cobol_set_pp_option`, `cobol_filename_restore`, `cobol_lineno(int)`, and `cobol_lineno(void)`.
- `gb4(size_t)` is a formatting helper for rendering potentially large sizes through a narrower printable type.
- `as_voidp(P)` is a small template helper that normalizes arbitrary pointers to `const void *`.
- `source_format_t` is the key data structure in the header. It tracks whether source layout is fixed, reference, or free format; whether the first file still needs heuristic inference; and the effective left/right margins.
- Context-stack exports `cdf_push*` and `cdf_pop*` provide public hooks for saving/restoring directive state categories independently or all at once.

## Control flow
- Most of the header is declarative, but `source_format_t` contains inline state transitions:
  - `indicator_column_set(int)` marks the format as explicit and derives fixed/reference semantics from the given indicator column.
  - `inference_pending()` returns whether the first file still needs heuristic format detection and clears the `first_file` flag on first call.
  - `description()`, `left_margin()`, and `right_margin()` provide computed views of the current format.
- Consumers call the push/pop API before and after nested directive scopes or copybook processing, but the actual stack mechanics live in `util.cc`.

## Dependencies
- GCC-specific diagnostic attributes are assumed via `ATTRIBUTE_GCOBOL_DIAG`.
- `description()` uses `gcc_unreachable()`, so the header expects GCC support headers/macros to be available to includers.
- `source_format_t::infer(...)` is only declared here; its implementation and any parser-driven heuristics live in `util.cc`.

## Integration points
- Parser/lexer code includes this header to reach all common COBOL utility services.
- `source_format_t` is shared across CDF processing and source reader logic, making this header part of the contract between directive handling and lexical layout decisions.
- The diagnostics declarations define the stable API through which parsing code emits fatal/internal messages without binding directly to GCC diagnostic internals.

## Risks
- Because `source_format_t` stores mutable parsing state, copying it incorrectly or using stale instances could desynchronize source-format decisions across nested scopes.
- The header assumes a GCC-internal compile environment; reusing it outside that context would fail because of attributes/macros like `ATTRIBUTE_GCOBOL_DIAG` and `gcc_unreachable`.
- The exposed push/pop API implies global shared state, so callers must pair operations correctly; misuse can corrupt parsing context without the header itself enforcing it.

## Test/build signals
- This header should compile only inside the COBOL front-end build where GCC diagnostic macros and line-map support are available.
- `source_format_t` behavior is testable via unit/integration coverage around indicator-column parsing and first-file inference decisions.
- The exported function set mirrors the major subsystems in `util.cc`, so any signature drift between header and implementation would be an immediate build-time signal.
