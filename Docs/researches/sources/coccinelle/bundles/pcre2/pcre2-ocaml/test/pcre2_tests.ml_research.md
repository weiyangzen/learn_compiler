# Research: sources/coccinelle/bundles/pcre2/pcre2-ocaml/test/pcre2_tests.ml

## Purpose
Expanded/generated OUnit test suite for the PCRE2 regexp PPX, representing the executable output of preprocessing `pa_ppx_test/pcre2_tests.ml`.

## Important APIs/Data Structures
- Mirrors the high-level test suite but with explicit generated calls to `Pcre2.regexp`, `Pcre2.exec`, `Pcre2.pmatch`, `Pcre2.substitute_substrings_first`, and related helpers.
- Retains the same OUnit suite structure and scenario coverage.

## Control Flow
Each PPX form has been lowered into explicit OCaml functions that compile regexps and manipulate matches directly. The runtime flow remains a set of deterministic OUnit assertions over those generated calls.

## Dependencies
Depends on `OUnit2` and the `Pcre2` library; unlike the source PPX test, it no longer depends on preprocessing at execution time.

## Integration Points
Acts as the committed runnable regression suite for environments where the generated OCaml should be tested directly. It also gives maintainers a concrete view of PPX expansion output.

## Risks
Because it is generated code, hand-editing is risky and drift from the PPX source is possible if regeneration is skipped. Debugging failures here can be harder because the readability is worse than the source test file.

## Test/Build Signals
This is a primary automated signal for the binding and PPX integration: passing means the generated code still enforces the expected matching, substitution, split, and flag semantics.
