# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic-test-paths-multithreaded-sarif.py

## Purpose
- Validates SARIF export for the multithreaded deadlock path.
- Ensures GCC serializes two thread flows with preserved execution order and thread labels.

## Important APIs/Data Structures
- Defines `sarif`, `test_basics`, `test_execution_successful`, and `test_result`.
- Important payload is one `codeFlows` entry containing two `threadFlows` named `Thread 1` and `Thread 2`.

## Control Flow
- After schema checks, the validator confirms `executionSuccessful == True`, then walks both thread flows and checks each event message and `executionOrder` value.
- This makes the test sensitive to cross-thread interleaving, not just to the final deadlock warning.

## Dependencies
- Depends on `pytest`, the testsuite SARIF helper, and the SARIF artifact emitted by `diagnostic-test-paths-multithreaded-sarif.c`.
- Assumes GCC maps multithreaded paths onto one SARIF code flow with multiple thread flows.

## Integration Points
- Consumes output from `diagnostic_plugin_test_paths.cc` scenario `example_4`.
- Indirectly validates helper methods like `add_thread` and `add_event_2_with_event_id` by checking their serialized result.

## Risks
- Even harmless event reordering can fail the test because `executionOrder` is asserted directly.
- The validator covers one deadlock scenario only.

## Test/Build Signals
- Executed via `run-sarif-pytest` after `verify-sarif-file`.
- Success requires two thread flows, six ordered locations, and the final deadlock warning text.
