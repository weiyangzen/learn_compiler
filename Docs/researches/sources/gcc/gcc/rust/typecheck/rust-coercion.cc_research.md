# Research: sources/gcc/gcc/rust/typecheck/rust-coercion.cc

## Purpose
This file implements the Rust coercion algorithm used throughout type checking. It is the front end's bridge between strict type equality and Rust's more permissive implicit conversions.

## Important APIs/data structures
- `Coerce(...)` commits successful inference/unification results; `TryCoerce(...)` probes without committing.
- `do_coercion(...)` is the central dispatcher.
- `coerce_never(...)` handles `!` fallback and interaction with inference variables.
- `coerce_unsafe_ptr(...)` and `coerce_borrowed_pointer(...)` cover raw-pointer and reference coercions.
- `coerce_unsized(...)` handles reference/pointer unsizing into slices and dyn objects and returns `CoerceUnsizedError`.

## Control flow
- `do_coercion(...)` first handles the `NEVER` type, then tries unsizing, then expected-type-driven pointer/reference coercions, then a final `unify_site_and(...)` fallback.
- `coerce_borrowed_pointer(...)` falls back to plain unification for non-reference receivers, but for reference receivers it checks mutability and then runs the inherited autoderef cycle.
- `coerce_unsized(...)` peels outer refs/pointers when needed, checks mutability, recognizes dyn-target unsizing, appends `INDIRECTION`/`UNSIZE`/reborrow adjustments, and otherwise reports a regular mismatch.
- `select(...)` is the `AutoderefCycle` hook: each candidate receiver form is unified against `expected`, and success snapshots the current adjustments into `try_result`.

## Dependencies
- Uses `rust-type-util.h`, `Analysis::Mappings`, `TypeCheckContext`, `AutoderefCycle`, and unification helpers such as `unify_site_and(...)`.

## Integration points
- Consumed by method resolution, operator resolution, assignment/return checking, match LUB computation, and explicit cast fallback.
- Its mutability diagnostics feed directly into user-facing borrow/reference errors.

## Risks
- The implementation explicitly notes it is simplified relative to rustc; missing coercion categories will show up as front-end incompatibilities.
- Some unsafe-unsize diagnostics are currently commented out, so error reporting can lag semantic rejection.
- Cast-site behavior modifies inference settings for raw-pointer coercions; a naive cleanup could regress valid `as` expressions.

## Test/build signals
- Success is visible in assignment, return, match-arm, method-self, and cast behavior across references, raw pointers, arrays/slices, and dyn traits.
- `rust_debug` instrumentation provides a clear trace of coercion decisions during failing compiler tests.
