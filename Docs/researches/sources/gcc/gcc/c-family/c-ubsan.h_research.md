# Research: sources/gcc/gcc/c-family/c-ubsan.h

## Purpose
This header exposes the C-family UndefinedBehaviorSanitizer instrumentation entry points. It is the public front-end declaration surface for injecting UBSan checks into GCC trees.

## Important APIs/Data Structures
- `tree ubsan_instrument_division (location_t, tree, tree);`
- `tree ubsan_instrument_shift (location_t, enum tree_code, tree, tree);`
- `tree ubsan_instrument_vla (location_t, tree);`
- `tree ubsan_instrument_return (location_t);`
- `tree ubsan_instrument_bounds (location_t, tree, tree *, bool);`
- `bool ubsan_array_ref_instrumented_p (const_tree);`
- `void ubsan_maybe_instrument_array_ref (tree *, bool);`
- `void ubsan_maybe_instrument_reference (tree *);`
- `void ubsan_maybe_instrument_member_call (tree, bool);`

## Control Flow
- No runtime logic exists in the header.
- The API is split between pure constructors that return instrumentation trees and mutating helpers that rewrite caller-owned tree pointers in place.

## Dependencies
- GCC `tree`, `const_tree`, `location_t`, and `enum tree_code` types from surrounding front-end headers.
- Implementation in `sources/gcc/gcc/c-family/c-ubsan.cc`.

## Integration Points
- Included by C-family semantic and conversion code when sanitizer instrumentation must be emitted.
- `c-convert.cc` uses these declarations for float-cast-related checks.
- The mutating APIs are intended for code paths that already own a tree node and can replace subexpressions in place.

## Risks
- Mixed ownership style in the API increases misuse risk: some functions return new trees, others mutate provided trees.
- Callers must apply these only in contexts where sanitizer flags and function context make sense.

## Test/Build Signals
- Build signal is straightforward: successful compilation and linkage against `c-ubsan.cc`.
- Runtime validation comes from sanitizer-focused front-end tests that ensure the declared entry points are called in the expected expression paths.
