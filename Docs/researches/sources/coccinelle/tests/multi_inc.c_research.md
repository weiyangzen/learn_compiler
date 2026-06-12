# Research: sources/coccinelle/tests/multi_inc.c

## Purpose
This file is a regression fixture for Coccinelle test coverage around multi inc. Its small, focused source shape gives the parser and semantic-patch engine a deterministic input for one matching or transformation scenario.

## Important APIs/data structures
Functions/entrypoints: main, f. Includes: multi_inc1.h.

## Control flow
The fixture executes through a minimal code path built around main, f. In the harness, the effective flow is parse -> semantic match/rewrite -> compare against expected success or failure behavior.

## Dependencies
Local dependencies from the listed set include sources/coccinelle/tests/multi_inc1.h.

## Integration points
Acts as a fixture for the `sources/coccinelle/tests` regression harness, so semantic-patch rules can match, reject, or rewrite this syntax shape. Its include surface ties it to header resolution and preprocessing behavior through multi_inc1.h. The callable surface centered on main, f gives transformation rules stable anchors for matching.

## Risks
Because this is a compact fixture, it usually covers one narrow parser or matcher edge case and may not expose interactions with larger translation units.

## Test/build signals
Primary signal is whether the Coccinelle test harness can parse and match this fixture in the intended way; these files are generally not standalone production code. If compiled at all, successful preprocessing is a weaker signal than the expected semantic-patch diff because many fixtures omit full type definitions or external declarations.
