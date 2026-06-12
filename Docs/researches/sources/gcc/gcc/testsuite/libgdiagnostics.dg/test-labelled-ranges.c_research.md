# Research: sources/gcc/gcc/testsuite/libgdiagnostics.dg/test-labelled-ranges.c

## Purpose
Tests diagnostics that attach multiple labeled secondary ranges to a primary error location, covering richer source-annotation rendering and SARIF annotations.

## Important APIs/Data Structures
Uses `begin_test` and `make_range` from `test-helpers.h`. Core APIs are `diagnostic_begin`, `diagnostic_set_location`, `diagnostic_add_location_with_label`, and `diagnostic_finish`. The primary location is the `+` operator, while secondary ranges label `42` as `int` and `"foo"` as `const char *`.

## Control Flow
`main` initializes sinks, computes the operator location, begins one error diagnostic, adds two labeled ranges, finalizes the mismatching-types message, and ends the test. Dg directives assert the multiline caret/label layout, then final hooks verify SARIF creation and semantic structure through `test-labelled-ranges.py`.

## Dependencies
Depends on `libgdiagnostics.h`, `test-helpers.h`, GCC dg directives, and the SARIF validators.

## Integration Points
This file is the producer for the shared Python SARIF test used by both the C and C++ labeled-range cases. It exercises the mapping from libgdiagnostics labeled locations to SARIF `annotations`.

## Risks
Labeled-range rendering is layout-sensitive. Small shifts in column handling, label ordering, or annotation encoding can break both text and SARIF expectations. The helper only covers two non-overlapping ranges on one line.

## Test/Build Signals
Passing confirms correct multi-range underlining in text output and correct SARIF `annotations` entries with expected spans and labels. It is the main structured-annotation signal in this subset.
