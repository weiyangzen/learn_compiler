# Research: sources/coccinelle/tests/pycocci/code/0001-proto3/proto3.h

## Purpose
This header is a regression fixture for Coccinelle test coverage around proto3. It supplies declarations or macros that companion test sources include so semantic-patch matching can exercise preprocessing and cross-file syntax handling.

## Important APIs/data structures
Functions/entrypoints: bch_l2l1, bch_sched_event, bch_empty_fifo. Types/structural names: PStack, BCState.

## Control flow
The fixture executes through a minimal code path built around bch_l2l1, bch_sched_event, bch_empty_fifo. In the harness, the effective flow is parse -> semantic match/rewrite -> compare against expected success or failure behavior.

## Dependencies
There are no explicit local file dependencies in the source; the main dependency is the Coccinelle parser and regression harness that consumes it.

## Integration points
Provides a miniature source/header pair consumed by the `pycocci` prototype-3 scripting test inputs. The callable surface centered on bch_l2l1, bch_sched_event, bch_empty_fifo gives transformation rules stable anchors for matching.

## Risks
Because this is a compact fixture, it usually covers one narrow parser or matcher edge case and may not expose interactions with larger translation units.

## Test/build signals
Primary signal is whether the Coccinelle test harness can parse and match this fixture in the intended way; these files are generally not standalone production code.
