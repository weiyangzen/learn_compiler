# Research: sources/coccinelle/bundles/pcre2/pcre2-ocaml/pa_ppx_test/Makefile

## Purpose
Bootstraps a generated test file by preprocessing the PPX/Camlp5-based source into the ordinary test directory.

## Important APIs/Data Structures
- `NOT_OCAMLFIND=not-ocamlfind`.
- Target `bootstrap` depends on `../test/pcre2_tests.ml`.
- Pattern rule preprocesses `%.ml` with `pa_ppx_regexp` and Camlp5 options into `../test/%.ml.NEW`, then renames it.

## Control Flow
Invoking `bootstrap` preprocesses the source in this directory and writes the expanded OCaml file into the regular test tree. `.SUFFIXES: .ml` limits implicit suffix behavior.

## Dependencies
Depends on `not-ocamlfind`, `pa_ppx_regexp`, `camlp5.pr_o`, and the relative test directory.

## Integration Points
This is the link between PPX-authored test sources and the checked/generated plain OCaml tests committed under `test/`.

## Risks
Toolchain drift in Camlp5 or the PPX package can change generated output or break preprocessing. The Makefile overwrites the test target, so regeneration discipline matters.

## Test/Build Signals
Successful preprocessing into `../test/pcre2_tests.ml` is the immediate signal. The downstream OUnit test suite then validates semantic correctness.
