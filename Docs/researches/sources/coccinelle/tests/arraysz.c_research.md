# Research: sources/coccinelle/tests/arraysz.c

## Purpose
- This small focused fixture exercises array syntax handling inside the Coccinelle `tests/` suite.
- The file is primarily an input specimen for parser, matcher, and rewrite validation rather than a standalone program.

## Important APIs/Data Structures
- Introduces aggregate/type names `signature, sig` for type-aware matching and pretty-print validation.
- Contains preprocessor definitions such as `NUM_SIGNATURES` that feed macro-sensitive parsing paths.

## Control Flow
- The body includes for loops, so the matcher and pretty-printer have to preserve or reason about those control edges.

## Dependencies
- At execution time this fixture depends on the Coccinelle test harness in `sources/coccinelle/testing.ml` / `testing.mli`, which pair test inputs with semantic patches and expected outputs by basename convention.

## Integration Points
- The filename integrates with the test runner through basename conventions: `testing.ml:testone` maps `foo.c` or `foo.cc` to `foo.cocci`, optional versioned variants, expected `.res`, and optional `.stdout` artifacts.
- The file contributes coverage for parser or rewrite regressions that would surface when `spatch --test`, `--ctestall`, or `--cpptestall` traverses the `tests/` tree.

## Risks
- Very small fixtures can become ambiguous: if the parser learns to reinterpret the token sequence differently, the test may fail for reasons unrelated to the targeted feature.

## Test/Build Signals
- File extension `.c` marks this as a C test asset.
- Line count is 10, which fits the pattern of a targeted regression specimen rather than production code.
