# Research: sources/coccinelle/tests/decdup.c

## Purpose
- This multi-case regression fixture exercises parser and transformation regression coverage inside the Coccinelle `tests/` suite.
- The file is primarily an input specimen for parser, matcher, and rewrite validation rather than a standalone program.

## Important APIs/Data Structures
- Defines callable symbols such as `attr_event_init, get_last_crashkernel, main` that give the semantic patch engine concrete syntax to match.
- Introduces aggregate/type names `seq_operations, attribute` for type-aware matching and pretty-print validation.

## Control Flow
- Parsing starts from top-level declarations and function bodies, with `attr_event_init` and peers acting as anchors for match discovery.
- The body includes conditional branches, alternative branches, for loops, while loops, goto-based flow, so the matcher and pretty-printer have to preserve or reason about those control edges.
- Multiple near-duplicate cases are packed into one file, which suggests the harness is checking repeated pattern application across several syntactic variants in a single parse unit.

## Dependencies
- At execution time this fixture depends on the Coccinelle test harness in `sources/coccinelle/testing.ml` / `testing.mli`, which pair test inputs with semantic patches and expected outputs by basename convention.

## Integration Points
- The filename integrates with the test runner through basename conventions: `testing.ml:testone` maps `foo.c` or `foo.cc` to `foo.cocci`, optional versioned variants, expected `.res`, and optional `.stdout` artifacts.
- The file contributes coverage for parser or rewrite regressions that would surface when `spatch --test`, `--ctestall`, or `--cpptestall` traverses the `tests/` tree.

## Risks
- The main risk is semantic drift between the fixture and its sibling semantic patch/expected-output files, because the source snippet itself encodes only half of the regression contract.

## Test/Build Signals
- File extension `.c` marks this as a C test asset.
- Line count is 74, which fits the pattern of a targeted regression specimen rather than production code.
