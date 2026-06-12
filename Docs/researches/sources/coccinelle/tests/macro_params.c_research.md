# Research: sources/coccinelle/tests/macro_params.c

## Purpose
This file is a regression fixture for Coccinelle test coverage around macro params. Its small, focused source shape gives the parser and semantic-patch engine a deterministic input for one matching or transformation scenario.

## Important APIs/data structures
Functions/entrypoints: MACRO, MACRO_2, main. Macros: MACRO, MACRO_2. Includes: stdlib.h.

## Control flow
The fixture executes through a minimal code path built around MACRO, MACRO_2, main. In the harness, the effective flow is parse -> semantic match/rewrite -> compare against expected success or failure behavior.

## Dependencies
Immediate dependencies are the included headers stdlib.h, plus the C preprocessor and parser behavior they trigger. Macro definitions in the file also make preprocessing order part of the dependency surface.

## Integration points
Acts as a fixture for the `sources/coccinelle/tests` regression harness, so semantic-patch rules can match, reject, or rewrite this syntax shape. Its include surface ties it to header resolution and preprocessing behavior through stdlib.h. The callable surface centered on MACRO, MACRO_2, main gives transformation rules stable anchors for matching.

## Risks
Because this is a compact fixture, it usually covers one narrow parser or matcher edge case and may not expose interactions with larger translation units. Macro-heavy constructs increase the chance that preprocessing mode changes alter token boundaries without obvious source edits.

## Test/build signals
Primary signal is whether the Coccinelle test harness can parse and match this fixture in the intended way; these files are generally not standalone production code. If compiled at all, successful preprocessing is a weaker signal than the expected semantic-patch diff because many fixtures omit full type definitions or external declarations.
