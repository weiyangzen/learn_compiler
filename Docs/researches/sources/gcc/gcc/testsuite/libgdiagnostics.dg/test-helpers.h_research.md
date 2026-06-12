# Research: sources/gcc/gcc/testsuite/libgdiagnostics.dg/test-helpers.h

## Purpose
Supplies common C-side libgdiagnostics test infrastructure: a reusable range constructor and a standardized begin/end harness that sets up text and SARIF sinks.

## Important APIs/Data Structures
Defines `make_range(...)` for single-line column spans, file-scope shared state `diag_mgr`, `main_file`, and `sarif_outfile`, plus `begin_test` and `end_test`. `begin_test` creates a manager, sets the tool name, registers the main file, adds a text sink, opens the SARIF output file, and conditionally adds a SARIF sink with `DIAGNOSTIC_SARIF_VERSION_2_1_0`. `end_test` releases the manager and closes the SARIF file.

## Control Flow
Producer tests call `begin_test` first, emit one or more diagnostics using the exposed globals, then call `end_test`. The helper centralizes sink wiring so individual tests focus on the diagnostic scenario under test.

## Dependencies
Depends on `libgdiagnostics.h`, the C stdio `FILE` API, and SARIF version constants from libgdiagnostics.

## Integration Points
Included by multiple C tests in this subset, including `test-error.c`, `test-error-with-note.c`, `test-fix-it-hint.c`, and `test-labelled-ranges.c`. It is the main bridge between per-test logic and the testsuite’s SARIF validation flow.

## Risks
The file uses mutable global state, so it is only safe under the tests’ single-process, single-test execution model. If sink setup changes here, many tests can fail at once, making it a high-blast-radius helper.

## Test/Build Signals
Indirectly validated by all dependent C tests. Broad multi-test failures in SARIF setup, tool naming, or sink lifecycle often trace back to this header.
