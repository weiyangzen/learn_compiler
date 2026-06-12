# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic-test-paths-4.py

## Purpose
- Validates HTML output for the callback-driven signal-handler path ending in `fprintf`.
- Covers both the main warning locus and the larger nine-event execution-path widget.

## Important APIs/Data Structures
- Uses one `test_paths` function and shared HTML helpers such as `assert_quoted_line`, `assert_annotation_line`, and `assert_frame`.
- Important asserted content includes the source line containing `fprintf(stderr, "LOG: %s", msg);` and the label `Execution path with 9 events`.

## Control Flow
- The validator first checks the ordinary warning locus table and then separately checks the execution-path block for interprocedural framing.
- That catches regressions where the source renderer works but the path widget does not.

## Dependencies
- Depends on `pytest`, `htmltest`, and the artifact emitted by `diagnostic-test-paths-4.c`.
- Assumes stable frame naming and event-range classes.

## Integration Points
- Consumes output from `diagnostic_plugin_test_paths.cc` scenario `example_3`.
- Ties the validator both to the plugin path narrative and to the precise source line in the C harness.

## Risks
- Line-number drift or DOM restructuring can break the assertions quickly.
- Only one callback path shape is covered.

## Test/Build Signals
- Executed via `run-html-pytest`.
- Success requires the `fprintf` warning locus and an execution path labeled `Execution path with 9 events`.
