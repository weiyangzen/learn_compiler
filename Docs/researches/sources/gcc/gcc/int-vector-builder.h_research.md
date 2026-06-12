# Research: sources/gcc/gcc/int-vector-builder.h

## Purpose
`int-vector-builder.h` defines `int_vector_builder<T>`, a thin specialization of GCC's generic `vector_builder` for integer-like vector constants. It provides the arithmetic and equality hooks needed to recognize repeated/stepped patterns and encode vector constants using the same compact representation conventions used by GCC `tree` and `rtx` constants.

## Important APIs/data structures
- Template class `int_vector_builder<T>` derives from `vector_builder<T, poly_uint64, int_vector_builder<T>>` using CRTP.
- Constructor surface:
  - Default constructor.
  - `int_vector_builder(poly_uint64 full_nelts, unsigned int npatterns, unsigned int nelts_per_pattern)` which immediately initializes a new vector layout via `new_vector`.
- Overridden/private hooks used by the base class:
  - `equal_p(T, T)` compares elements with `known_eq`.
  - `allow_steps_p()` returns `true`, enabling arithmetic progression detection.
  - `integral_p(T)` returns `true`, identifying the domain as integer-like.
  - `step(T, T)` computes `elt2 - elt1`.
  - `apply_step(T, unsigned int, T)` computes `base + factor * step`.
  - `can_elide_p(T)` returns `true`, allowing omission/compression opportunities.
  - `note_representative(T *, T)` is a no-op for this specialization.
  - `shape_nelts(poly_uint64)` returns its argument unchanged.
- `using parent::new_vector;` re-exposes the base initializer.

## Control flow
- Construction either leaves the builder empty or immediately calls `new_vector(full_nelts, npatterns, nelts_per_pattern)` to establish the intended encoded shape.
- Subsequent behavior is driven by the `vector_builder` base class, which calls back into this specialization when it needs to compare elements, derive a step between elements, synthesize elements from a base-plus-step pattern, or decide whether parts of the representation can be elided.
- Because all policy hooks are trivial arithmetic wrappers, the specialized control flow is essentially: compare with `known_eq`, infer constant stride by subtraction, and rebuild by repeated addition.

## Dependencies
- Includes `vector-builder.h`, which owns almost all storage and algorithmic behavior.
- Uses `poly_uint64` for possibly-polymorphic element counts.
- Assumes `T` supports `known_eq`, subtraction, addition, and multiplication by an unsigned factor, matching GCC's integer constant abstractions.

## Integration points
- Code building vector constants for `tree` or RTL integer domains can instantiate this builder instead of reimplementing pattern-detection logic.
- The class plugs into the generic `vector_builder` framework through CRTP, so any changes to hook semantics must stay aligned with base-class expectations.
- `shape_nelts` being identity indicates that this specialization does not reinterpret element-count shape, unlike other potential builders that may map logical counts into domain-specific layouts.

## Risks
- The template assumes integer-like algebra on `T`; using a type without the required operators or `known_eq` support will fail at compile time, often with template-heavy diagnostics.
- `allow_steps_p()` and `can_elide_p()` both unconditionally return `true`, so correctness depends on the base `vector_builder` only applying those optimizations in situations that are semantically valid for all supported integer-like `T`.
- `note_representative` is intentionally empty; if future integer domains need bookkeeping for canonical representatives, this specialization would need extension.

## Test/build signals
- The header is entirely inline/template-based, so validation is driven by compilation and downstream tests that instantiate the builder in vector-constant code paths.
- The class is small and policy-oriented, which signals that most behavioral coverage should be sought in `vector_builder` users rather than in a separate implementation file.
- Arithmetic and equality hooks are simple enough that regressions here would likely show up as changed vector-constant canonicalization or missed stepped-pattern folding.
