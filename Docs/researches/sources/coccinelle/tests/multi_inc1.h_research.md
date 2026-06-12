# Research: sources/coccinelle/tests/multi_inc1.h

## Purpose
This header is a regression fixture for Coccinelle test coverage around multi inc1. It supplies declarations or macros that companion test sources include so semantic-patch matching can exercise preprocessing and cross-file syntax handling.

## Important APIs/data structures
Includes: multi_inc2.h.

## Control flow
Runtime control flow is minimal; the important path is how the source is tokenized and attached to statements, declarations, or expressions. In the harness, the effective flow is parse -> semantic match/rewrite -> compare against expected success or failure behavior.

## Dependencies
Local dependencies from the listed set include sources/coccinelle/tests/multi_inc2.h.

## Integration points
Acts as a fixture for the `sources/coccinelle/tests` regression harness, so semantic-patch rules can match, reject, or rewrite this syntax shape. Its include surface ties it to header resolution and preprocessing behavior through multi_inc2.h.

## Risks
Because this is a compact fixture, it usually covers one narrow parser or matcher edge case and may not expose interactions with larger translation units.

## Test/build signals
Primary signal is whether the Coccinelle test harness can parse and match this fixture in the intended way; these files are generally not standalone production code.
