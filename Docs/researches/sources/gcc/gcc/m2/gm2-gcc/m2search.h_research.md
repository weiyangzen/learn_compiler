# Research: sources/gcc/gcc/m2/gm2-gcc/m2search.h

## Purpose
`m2search.h` is a small header exposing a search-path manipulation helper for the Modula-2 frontend.

## Important APIs/data structures
- Includes `dynamicstrings.h`.
- Declares one function:
  - `M2Search_PrependSearchPath (dynamicstrings_string *s)`
- The API suggests it mutates a dynamic string by prepending compiler-managed search path information.
- Uses an `EXTERN` macro, but the conditional is unusual: it tests `defined(m2search_h)` instead of a compilation-unit macro, so `EXTERN` always expands to empty inside this header after the include guard is set.

## Control flow
- No implementation logic is present.
- Intended usage is call-by-pointer mutation on a dynamic string accumulator.

## Dependencies
- Depends on the `dynamicstrings` abstraction.
- Semantically depends on an implementation file outside this subset.

## Integration points
- Likely participates in module/import resolution or command-line path assembly.
- The single mutator-style API suggests it is a support routine used by higher-level search and import code rather than a core semantic component.

## Risks
- The `EXTERN` macro condition is likely wrong or at least unconventional; because `m2search_h` is defined by the include guard, declarations compile without `extern`. That is harmless for prototypes in C/C++, but it is a signal of fragile header conventions.
- No implementation is available in this subset, so behavior and ordering guarantees are not verifiable here.

## Test/build signals
- Build signal is successful inclusion with `dynamicstrings_string` visible.
- Runtime signals are not available from this subset.
