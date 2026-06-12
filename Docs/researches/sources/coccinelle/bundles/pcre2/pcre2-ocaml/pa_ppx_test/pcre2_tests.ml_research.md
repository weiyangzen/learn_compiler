# Research: sources/coccinelle/bundles/pcre2/pcre2-ocaml/pa_ppx_test/pcre2_tests.ml

## Purpose
Authoritative PPX-level test source for `pa_ppx_regexp` integration with the PCRE2 backend.

## Important APIs/Data Structures
- OUnit test functions covering `[%match]`, `[%subst]`, `[%split]`, and `[%pattern]`.
- Exercises options such as `exc`, `raw`, `strings`, `pred`, `i`, `m`, `s`, `g`, and expression/string substitution forms.
- `suite` aggregates the tests and `run_test_tt_main` executes them.

## Control Flow
Each test function evaluates PPX-generated regexp code against fixed inputs and asserts exact results, exception behavior, or option semantics. The suite is then run when not in interactive mode.

## Dependencies
Depends on `OUnit2`, the PPX/Camlp5 preprocessing pipeline, and the `Pcre2` library.

## Integration Points
This file is the high-level behavioral specification for the regexp PPX syntax targeting PCRE2. It is also the source used to generate the expanded regression test in `test/pcre2_tests.ml`.

## Risks
Because the file validates generated syntax sugar rather than only library calls, failures can come from the PPX, the backend binding, or both. The test matrix is broad but still hand-picked.

## Test/Build Signals
This file itself is a test signal source: OUnit assertions cover matching, optional captures, multiline/dotall semantics, split output shapes, substitution syntax, and environment-substitution examples.
