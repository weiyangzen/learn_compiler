# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic_plugin_test_tree_expression_range.cc

## Purpose
- Implements the pre-genericize expression-range plugin in this subset.
- Its only job is to turn the location of the second argument to `__emit_expression_range` into a visible warning.

## Important APIs/Data Structures
- Important APIs are `walk_tree`, `CALL_EXPR_ARG`, `EXPR_LOCATION`, `get_range_from_loc`, and `warning_at`.
- `cb_walk_tree_fn` and `callback` traverse saved trees and filter specifically for `__emit_expression_range`.

## Control Flow
- `plugin_init` widens `max_width`, checks version compatibility, and registers `callback` for `PLUGIN_PRE_GENERICIZE`.
- When the callback sees the trigger call, it extracts argument 1, computes the source range from `EXPR_LOCATION`, and emits a `tree range ...` warning.

## Dependencies
- Depends on pre-generic tree walking and diagnostic range extraction.
- Unlike the show-trees plugin, it reports only the selected expression node and does not recurse.

## Integration Points
- Direct producer for the listed expression harness `diagnostic-test-expressions-1.c`.
- This file is the subset-B concrete implementation of the expression-range plugin family mentioned in that harness.

## Risks
- Pre-generic locations can diverge from later-phase locations, which is useful for testing but also means behavior is phase-specific.
- The plugin assumes the second variadic argument is always the interesting expression.

## Test/Build Signals
- Contains `/* { dg-options "-O" } */` and uses `PLUGIN_PRE_GENERICIZE` rather than a registered pass.
- Success is observable through `tree range line:col-line:col` warnings at helper invocations.
