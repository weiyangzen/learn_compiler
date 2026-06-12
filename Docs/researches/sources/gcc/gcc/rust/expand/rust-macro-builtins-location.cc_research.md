# Research: sources/gcc/gcc/rust/expand/rust-macro-builtins-location.cc

## Purpose
Implements source-location builtin macros `file!`, `column!`, and `line!`.

## Important APIs/Data Structures
- `MacroBuiltin::file_handler(...)`: returns the current source file as a string literal.
- `MacroBuiltin::column_handler(...)`: returns the invocation column as a `u32` literal.
- `MacroBuiltin::line_handler(...)`: returns the invocation line as a `u32` literal.
- Uses `LOCATION_FILE`, `LOCATION_COLUMN`, and `LOCATION_LINE`.

## Control Flow
Each handler is trivial: read source-location data from `invoc_locus`, build one literal AST node plus the corresponding token, and wrap it in an `AST::Fragment`.

## Dependencies
- `rust-ast-fragment.h`, `rust-macro-builtins.h`, `rust-macro-builtins-helpers.h`.

## Integration Points
- Registered directly in `rust-macro-builtins.cc`.
- These handlers provide compile-time constants and do not require parser interaction beyond the invocation locus.

## Risks
- Correctness depends on the locus being propagated accurately through prior parsing and macro expansion stages.
- No validation exists for remapped or synthetic locations.

## Test/Build Signals
No diagnostics are emitted here. The main signals are literal value correctness in expanded AST and generated tokens matching the locus.
