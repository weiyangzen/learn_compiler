# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic-test-nesting-sarif.py

## Purpose
- Validates the SARIF representation of nested diagnostics.
- Focuses on `relatedLocations` and their `nestingLevel` values.

## Important APIs/Data Structures
- Defines `sarif`, `test_basics`, and `test_nested_result`.
- Important payload is `results[0]['relatedLocations']`, which should contain 12 nested-note entries under one top-level error.

## Control Flow
- After schema checks, the script verifies one `top-level error` result and then walks every related location to confirm text and depth.
- Children must use `nestingLevel == 1`; grandchildren must use `nestingLevel == 2`.

## Dependencies
- Depends on `pytest`, the testsuite SARIF helper, and the SARIF file emitted by `diagnostic-test-nesting-sarif.c`.
- Assumes GCC models nested notes as related locations rather than as separate results.

## Integration Points
- Consumes output from `diagnostic_plugin_test_nesting.cc` and is the machine-readable complement to the HTML nesting validator.
- Its expected counts come directly from the plugin loops.

## Risks
- Reordering note emission or changing the SARIF nesting mapping can fail the test even if all messages remain present.
- The validator covers one fixed tree shape only.

## Test/Build Signals
- Run after `verify-sarif-file` via `run-sarif-pytest`.
- Success requires 12 related locations with the expected message text and nesting levels.
