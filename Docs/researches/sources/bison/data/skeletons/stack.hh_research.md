# Research: sources/bison/data/skeletons/stack.hh

## Purpose
`stack.hh` is the small reusable C++ stack helper skeleton used by Bison's deterministic C++ parser skeletons. It defines the `stack<T, S>` container abstraction that presents top-of-stack indexing while storing elements in a standard sequential container.

## Important APIs/Data Structures
- `b4_stack_file` optionally names a legacy standalone output file (`stack.hh`) for older header layouts.
- `b4_stack_define` emits the actual template class `stack<T, S = std::vector<T>>`.
- Core APIs:
  - `operator[](index)` for top-relative random access.
  - `push(YY_MOVE_REF(T))` to append an element by invoking `move`.
  - `pop(n)` and `clear()` for removal.
  - `size()`, `begin()`, and `end()`.
  - Nested `slice` for top-relative range views during reductions and location calculations.
- Internal storage is `S seq_`, typically `std::vector<T>`.

## Control Flow
- The file first decides whether a separate legacy `stack.hh` file should still be emitted in header mode.
- `b4_stack_define` expands inline into parser class declarations, so most modern generated parsers embed the stack type instead of including a separate file.
- At runtime, deterministic parsers use `push`, `pop`, top-relative indexing, and `slice` objects to manage parse states and symbols.
- If `b4_stack_file` is active, the file additionally emits a compatibility output file explaining that the standalone header is obsolete for modern Bison versions.

## Dependencies
- Relies on C++ skeleton support macros such as `YY_NOEXCEPT`, `YY_MOVE_REF`, `YY_MOVE`, and version guards around move/delete semantics.
- Assumes `T` provides a `move` member used by `push`.
- Typically instantiated by `lalr1.cc` with `stack_symbol_type`.

## Integration Points
- `lalr1.cc` includes this skeleton and uses the emitted `stack` template for `yystack_`.
- The nested `slice` type is consumed by location-defaulting logic to inspect RHS symbols during reductions.
- Legacy generated `stack.hh` output serves only as a compatibility aid for older build systems.

## Risks
- `push` depends on a custom `move` method instead of direct move construction, so changes in symbol types or move protocol must stay aligned with this helper.
- Top-relative indexing is intentionally reversed from the underlying container; off-by-one mistakes here would corrupt every reduction path.
- The compatibility output can mask assumptions in external build scripts if users still depend on the old separate header behavior.

## Test/Build Signals
- Deterministic C++ parser generation and compilation are the main signals, especially reductions that use `stack::slice`.
- Compatibility coverage should verify that old-style external `stack.hh` generation still occurs where required by version/header settings.
