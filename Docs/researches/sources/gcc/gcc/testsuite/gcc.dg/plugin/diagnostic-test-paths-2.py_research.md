# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic-test-paths-2.py

## Purpose
- Validates the HTML representation of an inline diagnostic path for the null-flow `PyList_Append` example.
- Checks that the execution-path widget preserves the three-event storyline and the frame labeling.

## Important APIs/Data Structures
- Uses `html_tree` and one `test_paths` function built on shared `htmltest` helpers.
- Important DOM contracts include `execution-path`, `event-ranges`, `stack-frame-with-margin`, and a frame named `make_a_list_of_random_ints_badly`.

## Control Flow
- The validator loads the HTML artifact, confirms the diagnostic card, and then descends into the execution-path table to verify event layout and frame markup.
- That proves the formatter preserved a path rather than only a single highlighted source line.

## Dependencies
- Depends on `pytest`, `htmltest`, and the artifact emitted by `diagnostic-test-paths-2.c`.
- Assumes the current HTML class names used by GCC's execution-path widget.

## Integration Points
- Consumes output from `diagnostic_plugin_test_paths.cc` scenario `example_1`.
- It is the structured HTML counterpart to the text-only expectations in `diagnostic-test-paths-1.c`.

## Risks
- A DOM refactor can fail this test without changing the semantic path.
- The validator samples the widget shape rather than exhaustively checking every emitted attribute.

## Test/Build Signals
- Executed via `run-html-pytest`.
- Success requires an execution path labeled `Execution path with 3 events` and a stack frame for `make_a_list_of_random_ints_badly`.
