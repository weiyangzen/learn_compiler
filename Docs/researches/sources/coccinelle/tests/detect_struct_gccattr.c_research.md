# Research: sources/coccinelle/tests/detect_struct_gccattr.c

## Purpose
- This multi-case regression fixture exercises syntactic feature detection, attribute parsing or rewriting inside the Coccinelle `tests/` suite.
- The file is primarily an input specimen for parser, matcher, and rewrite validation rather than a standalone program.

## Important APIs/Data Structures
- Introduces aggregate/type names `abcd` for type-aware matching and pretty-print validation.

## Control Flow
- The snippet is mostly straight-line declarations/expressions, so control-flow interest comes from statement boundaries and expression nesting rather than branches.
- Multiple near-duplicate cases are packed into one file, which suggests the harness is checking repeated pattern application across several syntactic variants in a single parse unit.

## Dependencies
- At execution time this fixture depends on the Coccinelle test harness in `sources/coccinelle/testing.ml` / `testing.mli`, which pair test inputs with semantic patches and expected outputs by basename convention.

## Integration Points
- The filename integrates with the test runner through basename conventions: `testing.ml:testone` maps `foo.c` or `foo.cc` to `foo.cocci`, optional versioned variants, expected `.res`, and optional `.stdout` artifacts.
- The file contributes coverage for parser or rewrite regressions that would surface when `spatch --test`, `--ctestall`, or `--cpptestall` traverses the `tests/` tree.

## Risks
- Very small fixtures can become ambiguous: if the parser learns to reinterpret the token sequence differently, the test may fail for reasons unrelated to the targeted feature.

## Test/Build Signals
- File extension `.c` marks this as a C test asset.
- Line count is 47, which fits the pattern of a targeted regression specimen rather than production code.
