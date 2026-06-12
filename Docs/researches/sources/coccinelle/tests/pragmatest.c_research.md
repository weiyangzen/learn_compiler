# Research: sources/coccinelle/tests/pragmatest.c

## Purpose
This file is a regression fixture for Coccinelle test coverage around pragmatest. Its small, focused source shape gives the parser and semantic-patch engine a deterministic input for one matching or transformation scenario.

## Important APIs/data structures
Functions/entrypoints: two, inline, one, three. Macros: foo.

## Control flow
The fixture executes through a minimal code path built around two, inline, one, three. In the harness, the effective flow is parse -> semantic match/rewrite -> compare against expected success or failure behavior.

## Dependencies
There are no explicit local file dependencies in the source; the main dependency is the Coccinelle parser and regression harness that consumes it. Macro definitions in the file also make preprocessing order part of the dependency surface.

## Integration points
Acts as a fixture for the `sources/coccinelle/tests` regression harness, so semantic-patch rules can match, reject, or rewrite this syntax shape. The callable surface centered on two, inline, one, three gives transformation rules stable anchors for matching.

## Risks
Because this is a compact fixture, it usually covers one narrow parser or matcher edge case and may not expose interactions with larger translation units. Macro-heavy constructs increase the chance that preprocessing mode changes alter token boundaries without obvious source edits. Pragma handling is compiler- and parser-sensitive, so integration failures may come from front-end treatment rather than semantic-patch logic.

## Test/build signals
Primary signal is whether the Coccinelle test harness can parse and match this fixture in the intended way; these files are generally not standalone production code. If compiled at all, successful preprocessing is a weaker signal than the expected semantic-patch diff because many fixtures omit full type definitions or external declarations.
