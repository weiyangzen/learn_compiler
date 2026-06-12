# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic_plugin_test_show_locus.cc

## Purpose
- Implements the synthetic show-locus producer that fabricates rich locations, labels, rulers, carets, and fix-it hints for named functions.
- It exists so the diagnostics printer can be tested without depending on organically produced compiler ranges.

## Important APIs/Data Structures
- Important APIs are `get_loc`, `rich_location`, `gcc_rich_location`, `add_range`, the various `add_fixit_*` helpers, `diagnostic_show_locus`, and custom `custom_diagnostic_text_finalizer`.
- The file also uses `diagnostics::file_cache` and `text_range_label` for the many-nested-locations stress case.

## Control Flow
- `plugin_init` optionally enables forced color from the `color` plugin argument and registers a GIMPLE pass after `ssa`.
- For each named function such as `test_simple`, `test_very_wide_line`, or `test_many_nested_locations`, `test_show_locus` constructs a synthetic rich location and emits one warning or note.

## Dependencies
- Depends on GCC line maps, rich-location support, text finalization hooks, and file-cache access to source lines.
- The header comment highlights a major test constraint: all code must stay within one ordinary line map and avoid macros.

## Integration Points
- Direct producer for all listed `diagnostic-test-show-locus-*` harnesses and for `diagnostic-test-show-locus.py`.
- Its named-function dispatch is why the harnesses are collections of carefully spaced, semantically irrelevant functions.

## Risks
- The plugin is extremely sensitive to line/column math and line-map behavior.
- It overrides text finalization for its cases, so it is also coupled to GCC internals around sink finalization.

## Test/Build Signals
- Contains `/* { dg-options "-O" } */`, version checking, and one optional `color` plugin argument.
- Success appears as deterministic caret art, fix-it streams, or patch output that the harness files match exactly.
