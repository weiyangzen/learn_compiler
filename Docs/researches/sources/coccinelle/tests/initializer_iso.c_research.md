# Research: sources/coccinelle/tests/initializer_iso.c

## Purpose
- This multi-case regression fixture exercises initializer parsing, isomorphism behavior inside the Coccinelle `tests/` suite.
- The file is primarily an input specimen for parser, matcher, and rewrite validation rather than a standalone program.

## Important APIs/Data Structures
- Defines callable symbols such as `foo, my_proc_info, my_proc_info2, not_proc_info` that give the semantic patch engine concrete syntax to match.
- Introduces aggregate/type names `SHT` for type-aware matching and pretty-print validation.

## Control Flow
- Parsing starts from top-level declarations and function bodies, with `foo` and peers acting as anchors for match discovery.
- The snippet is mostly straight-line declarations/expressions, so control-flow interest comes from statement boundaries and expression nesting rather than branches.

## Dependencies
- At execution time this fixture depends on the Coccinelle test harness in `sources/coccinelle/testing.ml` / `testing.mli`, which pair test inputs with semantic patches and expected outputs by basename convention.

## Integration Points
- The filename integrates with the test runner through basename conventions: `testing.ml:testone` maps `foo.c` or `foo.cc` to `foo.cocci`, optional versioned variants, expected `.res`, and optional `.stdout` artifacts.
- The file contributes coverage for parser or rewrite regressions that would surface when `spatch --test`, `--ctestall`, or `--cpptestall` traverses the `tests/` tree.

## Risks
- The main risk is semantic drift between the fixture and its sibling semantic patch/expected-output files, because the source snippet itself encodes only half of the regression contract.

## Test/Build Signals
- File extension `.c` marks this as a C test asset.
- Line count is 26, which fits the pattern of a targeted regression specimen rather than production code.
