# Research: sources/gcc/gcc/rust/rust-gcc.h

## Purpose
Declares the lightweight variable wrapper classes used at the frontend/backend boundary: `Bvariable` for general variables, including zero-sized global handling, and `LocalVariable` for simpler local cases.

## Important APIs/data structures
- `class Bvariable`
  - constructors storing a GCC `tree` plus optional original type
  - `tree get_tree(location_t) const`
  - `tree get_decl() const`
  - `static Bvariable* error_variable()`
- `class LocalVariable`
  - constructor storing a `tree`
  - `tree get_tree(location_t) const`
  - `tree get_decl() const`
  - `static LocalVariable error_variable()`
  - implicit conversion operator to `Bvariable*`
- Stored state:
  - `Bvariable::t_`, `Bvariable::orig_type_`
  - `LocalVariable::t`

## Control flow
This header defines wrappers rather than workflow. The intended flow is:
1. Backend builders return `Bvariable*` or `LocalVariable`.
2. Later expression builders call `get_tree(location_t)` to obtain a usable expression tree.
3. For zero-sized globals, `Bvariable` can preserve both the emitted declaration type and the original semantic type.
4. Error sentinel helpers let compilation continue after internal frontend failures.

`LocalVariable` is explicitly documented as the simple case where no alternate original type is needed.

## Dependencies
- Includes `rust-location.h`.
- Depends on GCC `tree` being visible at inclusion points.
- Implemented concretely in `rust-gcc.cc`.

## Integration points
- Used extensively by `rust-backend.h` APIs for globals, locals, temporaries, parameters, and assignment/expression building.
- `Bvariable` abstraction is the mechanism that hides zero-sized global workaround details from most frontend callers.

## Risks
- The implicit `LocalVariable -> Bvariable*` conversion allocates with `new`, which shifts ownership concerns to callers and can hide allocation at call sites.
- The header assumes `tree` is already available from surrounding includes rather than including it directly.
- Zero-sized-type semantics rely on `orig_type_` being set correctly when needed.

## Test/build signals
- No tests are declared here.
- Any mismatch with `rust-gcc.cc` method definitions will surface at build/link time.
