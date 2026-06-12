# Research: sources/coccinelle/tests/weirdinit_failure.c

## Purpose
This file is a negative regression fixture for Coccinelle test coverage around weirdinit failure. Its small, focused source shape gives the parser and semantic-patch engine a deterministic input for one matching or transformation scenario.

## Important APIs/data structures
Functions/entrypoints: cmm_ioctl, _IOC_NR.

## Control flow
The fixture executes through a minimal code path built around cmm_ioctl, _IOC_NR. In the harness, the effective flow is parse -> semantic match/rewrite -> compare against expected success or failure behavior.

## Dependencies
There are no explicit local file dependencies in the source; the main dependency is the Coccinelle parser and regression harness that consumes it.

## Integration points
Acts as a fixture for the `sources/coccinelle/tests` regression harness, so semantic-patch rules can match, reject, or rewrite this syntax shape. The callable surface centered on cmm_ioctl, _IOC_NR gives transformation rules stable anchors for matching.

## Risks
The filename marks this as a negative or formatting-sensitive fixture, so harmless whitespace or parser-normalization changes can flip the expected outcome.

## Test/build signals
Primary signal is whether the Coccinelle test harness can parse and match this fixture in the intended way; these files are generally not standalone production code. If compiled at all, successful preprocessing is a weaker signal than the expected semantic-patch diff because many fixtures omit full type definitions or external declarations. The `_failure` or `_spacingfailure` suffix suggests the expected result is parser rejection or mismatch preservation rather than successful rewrite output.
