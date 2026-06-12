# Research: sources/coccinelle/bundles/pcre2/pcre2-ocaml/test/old_pcre2_tests.ml

## Purpose
Small legacy OUnit suite preserving coverage for `full_split` behavior independent of the newer PPX-oriented tests.

## Important APIs/Data Structures
- Uses `Pcre2.full_split` and the `split_result` constructors `Text`, `Delim`, `Group`, and `NoGroup`.
- Single OUnit test `simple_test`.

## Control Flow
The test runs a couple of `full_split` examples and asserts exact structural output lists, then registers that test in a suite.

## Dependencies
Depends on `OUnit2` and `Pcre2`.

## Integration Points
Provides direct non-PPX validation of one of the library's more structured result types.

## Risks
Coverage is intentionally small and focused, so it does not protect much beyond split result structure.

## Test/Build Signals
Passing this suite confirms stable `full_split` semantics for the checked delimiter/capture cases.
