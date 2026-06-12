# Research: sources/coccinelle/tests/pycocci/code/0001-proto3/proto3.c

## Purpose
This file is a regression fixture for Coccinelle test coverage around proto3. Its small, focused source shape gives the parser and semantic-patch engine a deterministic input for one matching or transformation scenario.

## Important APIs/data structures
Functions/entrypoints: bch_sched_event, schedule_work. Types/structural names: BCState. Includes: proto3.h.

## Control flow
The fixture executes through a minimal code path built around bch_sched_event, schedule_work. In the harness, the effective flow is parse -> semantic match/rewrite -> compare against expected success or failure behavior.

## Dependencies
Local dependencies from the listed set include sources/coccinelle/tests/pycocci/code/0001-proto3/proto3.h.

## Integration points
Provides a miniature source/header pair consumed by the `pycocci` prototype-3 scripting test inputs. Its include surface ties it to header resolution and preprocessing behavior through proto3.h. The callable surface centered on bch_sched_event, schedule_work gives transformation rules stable anchors for matching.

## Risks
Because this is a compact fixture, it usually covers one narrow parser or matcher edge case and may not expose interactions with larger translation units.

## Test/build signals
Primary signal is whether the Coccinelle test harness can parse and match this fixture in the intended way; these files are generally not standalone production code. If compiled at all, successful preprocessing is a weaker signal than the expected semantic-patch diff because many fixtures omit full type definitions or external declarations.
