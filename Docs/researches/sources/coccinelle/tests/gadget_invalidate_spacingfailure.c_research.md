# Research: sources/coccinelle/tests/gadget_invalidate_spacingfailure.c

## Purpose
- This small focused fixture exercises domain-specific gadget examples, identifier constraints inside the Coccinelle `tests/` suite.
- The file is primarily an input specimen for parser, matcher, and rewrite validation rather than a standalone program.
- It is named as a negative case, so the expected signal is a parse/match/transform failure rather than a successful rewrite.
- The name also marks whitespace preservation as part of the expected failure mode.

## Important APIs/Data Structures
- Defines callable symbols such as `allocate_memory, main` that give the semantic patch engine concrete syntax to match.
- Introduces aggregate/type names `particle_data, sph_particle_data` for type-aware matching and pretty-print validation.

## Control Flow
- Parsing starts from top-level declarations and function bodies, with `allocate_memory` and peers acting as anchors for match discovery.
- The body includes explicit returns, so the matcher and pretty-printer have to preserve or reason about those control edges.

## Dependencies
- Direct source dependencies are the included headers `stdlib.h`.
- At execution time this fixture depends on the Coccinelle test harness in `sources/coccinelle/testing.ml` / `testing.mli`, which pair test inputs with semantic patches and expected outputs by basename convention.

## Integration Points
- The filename integrates with the test runner through basename conventions: `testing.ml:testone` maps `foo.c` or `foo.cc` to `foo.cocci`, optional versioned variants, expected `.res`, and optional `.stdout` artifacts.
- The file contributes coverage for parser or rewrite regressions that would surface when `spatch --test`, `--ctestall`, or `--cpptestall` traverses the `tests/` tree.

## Risks
- Because the case is intentionally named as a failure, accidental parser acceptance or rewrite success would silently weaken the negative-regression signal.
- Whitespace-sensitive expected output can make the test brittle across pretty-printer changes even when structural matching remains correct.

## Test/Build Signals
- File extension `.c` marks this as a C test asset.
- Line count is 12, which fits the pattern of a targeted regression specimen rather than production code.
- `_failure` in the basename is an explicit negative-test marker.
- `_spacingfailure` signals that formatting preservation is part of the assertion.
- Includes present: `stdlib.h`.
