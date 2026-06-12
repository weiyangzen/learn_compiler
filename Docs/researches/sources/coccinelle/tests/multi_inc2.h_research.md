# Research: sources/coccinelle/tests/multi_inc2.h

## Purpose
This header is a regression fixture for Coccinelle test coverage around multi inc2. It supplies declarations or macros that companion test sources include so semantic-patch matching can exercise preprocessing and cross-file syntax handling.

## Important APIs/data structures
The important data shape is the raw token stream and statement/declaration layout rather than any rich API surface.

## Control flow
Runtime control flow is minimal; the important path is how the source is tokenized and attached to statements, declarations, or expressions. In the harness, the effective flow is parse -> semantic match/rewrite -> compare against expected success or failure behavior.

## Dependencies
There are no explicit local file dependencies in the source; the main dependency is the Coccinelle parser and regression harness that consumes it.

## Integration points
Acts as a fixture for the `sources/coccinelle/tests` regression harness, so semantic-patch rules can match, reject, or rewrite this syntax shape.

## Risks
Because this is a compact fixture, it usually covers one narrow parser or matcher edge case and may not expose interactions with larger translation units.

## Test/build signals
Primary signal is whether the Coccinelle test harness can parse and match this fixture in the intended way; these files are generally not standalone production code.
