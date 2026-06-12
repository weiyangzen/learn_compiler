# Research: sources/coccinelle/tests/includes-bug-3.h

## Purpose
- This small focused fixture exercises include handling inside the Coccinelle `tests/` suite.
- The file is primarily an input specimen for parser, matcher, and rewrite validation rather than a standalone program.

## Important APIs/Data Structures
- Defines callable symbols such as `foo` that give the semantic patch engine concrete syntax to match.

## Control Flow
- This header fixture has no runtime execution path; the relevant flow is preprocessor expansion and declaration parsing when another test includes it.

## Dependencies
- Direct source dependencies are the included headers `includes-bug.h`.
- At execution time this fixture depends on the Coccinelle test harness in `sources/coccinelle/testing.ml` / `testing.mli`, which pair test inputs with semantic patches and expected outputs by basename convention.

## Integration Points
- The filename integrates with the test runner through basename conventions: `testing.ml:testone` maps `foo.c` or `foo.cc` to `foo.cocci`, optional versioned variants, expected `.res`, and optional `.stdout` artifacts.
- The file contributes coverage for parser or rewrite regressions that would surface when `spatch --test`, `--ctestall`, or `--cpptestall` traverses the `tests/` tree.
- Header fixtures also integrate indirectly when neighboring test files include them to exercise include resolution, macro context, or declaration carry-over.

## Risks
- The main risk is semantic drift between the fixture and its sibling semantic patch/expected-output files, because the source snippet itself encodes only half of the regression contract.

## Test/Build Signals
- File extension `.h` marks this as a header test asset.
- Line count is 6, which fits the pattern of a targeted regression specimen rather than production code.
- Includes present: `includes-bug.h`.
