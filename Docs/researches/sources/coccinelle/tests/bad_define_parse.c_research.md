# Research: sources/coccinelle/tests/bad_define_parse.c

## Purpose
- This small focused fixture exercises negative parsing or semantic regression, macro definition handling inside the Coccinelle `tests/` suite.
- The file is primarily an input specimen for parser, matcher, and rewrite validation rather than a standalone program.

## Important APIs/Data Structures
- Defines callable symbols such as `main` that give the semantic patch engine concrete syntax to match.
- Contains preprocessor definitions such as `NEED_REPLIES` that feed macro-sensitive parsing paths.

## Control Flow
- Parsing starts from top-level declarations and function bodies, with `main` and peers acting as anchors for match discovery.
- The snippet is mostly straight-line declarations/expressions, so control-flow interest comes from statement boundaries and expression nesting rather than branches.

## Dependencies
- Direct source dependencies are the included headers `file.h, X11/extensions/panoramiXproto.h`.
- At execution time this fixture depends on the Coccinelle test harness in `sources/coccinelle/testing.ml` / `testing.mli`, which pair test inputs with semantic patches and expected outputs by basename convention.

## Integration Points
- The filename integrates with the test runner through basename conventions: `testing.ml:testone` maps `foo.c` or `foo.cc` to `foo.cocci`, optional versioned variants, expected `.res`, and optional `.stdout` artifacts.
- The file contributes coverage for parser or rewrite regressions that would surface when `spatch --test`, `--ctestall`, or `--cpptestall` traverses the `tests/` tree.

## Risks
- The main risk is semantic drift between the fixture and its sibling semantic patch/expected-output files, because the source snippet itself encodes only half of the regression contract.

## Test/Build Signals
- File extension `.c` marks this as a C test asset.
- Line count is 10, which fits the pattern of a targeted regression specimen rather than production code.
- Includes present: `file.h, X11/extensions/panoramiXproto.h`.
