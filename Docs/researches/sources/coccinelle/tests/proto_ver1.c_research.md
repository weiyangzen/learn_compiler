# Research: sources/coccinelle/tests/proto_ver1.c

## Purpose
This file is a regression fixture for Coccinelle test coverage around proto. Its small, focused source shape gives the parser and semantic-patch engine a deterministic input for one matching or transformation scenario.

## Important APIs/data structures
Functions/entrypoints: bch_l2l1, bch_sched_event, bch_empty_fifo, schedule_work. Types/structural names: PStack, BCState.

## Control flow
The fixture executes through a minimal code path built around bch_l2l1, bch_sched_event, bch_empty_fifo, schedule_work. In the harness, the effective flow is parse -> semantic match/rewrite -> compare against expected success or failure behavior.

## Dependencies
There are no explicit local file dependencies in the source; the main dependency is the Coccinelle parser and regression harness that consumes it.

## Integration points
Acts as a fixture for the `sources/coccinelle/tests` regression harness, so semantic-patch rules can match, reject, or rewrite this syntax shape. The callable surface centered on bch_l2l1, bch_sched_event, bch_empty_fifo, schedule_work gives transformation rules stable anchors for matching.

## Risks
Because this is a compact fixture, it usually covers one narrow parser or matcher edge case and may not expose interactions with larger translation units. This variant appears to track version-specific behavior, so assumptions can drift if the paired base test evolves independently.

## Test/build signals
Primary signal is whether the Coccinelle test harness can parse and match this fixture in the intended way; these files are generally not standalone production code. If compiled at all, successful preprocessing is a weaker signal than the expected semantic-patch diff because many fixtures omit full type definitions or external declarations.
