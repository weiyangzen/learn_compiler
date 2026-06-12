# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic-test-nesting-html.py

## Purpose
- Validates that nested diagnostics become a nested HTML list rather than a flat message stream.
- Checks both message ordering and explicit parent-child DOM structure.

## Important APIs/Data Structures
- Uses an autouse `html_tree` fixture and one `test_nesting` function.
- Important asserted details are message ids like `gcc-diag-0-message` and the nested `<ul>/<li>` structure under each child note.

## Control Flow
- The validator first confirms the flattened ordering of all 13 messages and then separately walks the nested list structure.
- That combination catches cases where all notes exist but hierarchy is lost.

## Dependencies
- Depends on `pytest`, the `htmltest` helper, and the HTML artifact emitted by `diagnostic-test-nesting-html.c`.
- Assumes GCC's HTML backend uses list nesting and stable ids for diagnostics.

## Integration Points
- Consumes output from `diagnostic_plugin_test_nesting.cc` through the HTML harness.
- Its expectations mirror the plugin's fixed loop shape of three children with three grandchildren each.

## Risks
- DOM reshaping or id allocation changes can break the validator quickly.
- It checks structure, not CSS rendering, so purely visual regressions could still pass.

## Test/Build Signals
- Executed via `run-html-pytest`.
- Success requires 1 root diagnostic, 3 child nodes, and 9 grandchildren arranged in the expected HTML tree.
