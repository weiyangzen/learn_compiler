# Research: sources/gcc/gcc/m2/gm2-gcc/m2assert.h

## Purpose
`m2assert.h` centralizes assertion helpers for the GM2 GCC bridge. It provides macros for tree-aware conditions and boolean sanity checks, plus a declaration for location validation.

## Important APIs/Data Structures
- Macros: `ASSERT(X, Y)`, `ASSERT_BOOL(X)`, `ASSERT_CONDITION(X)`.
- Exported function: `m2assert_AssertLocation(location_t location)`.
- `ASSERT` is tree-aware and calls `debug_tree(Y)` before `internal_error`.

## Control Flow
Each macro follows a fail-fast pattern:
1. Evaluate a predicate.
2. If false, optionally dump context (`debug_tree` for `ASSERT`).
3. Call `internal_error` with file and line metadata.

## Dependencies
- Relies on GCC functions/macros such as `debug_tree` and `internal_error`.
- The location assertion depends on `location_t`, provided transitively by bridge includes.

## Integration Points
- Used across bridge files like `m2block.cc` to enforce invariants on scopes, declarations, and statement lists.
- The boolean-specific macro is useful where C integer truthiness could mask logic bugs.

## Risks
- Macros evaluate arguments inline, so side-effectful expressions are dangerous.
- `ASSERT_BOOL` assumes exact `0` or `1`, which is stricter than ordinary C/C++ truthiness.
- Fatal internal errors are appropriate for compiler invariants but harsh for recoverable conditions.

## Test/Build Signals
- Main signal is widespread compilation and usage across bridge files.
- In debug-oriented regression runs, failing assertions should produce informative tree dumps and source locations.
