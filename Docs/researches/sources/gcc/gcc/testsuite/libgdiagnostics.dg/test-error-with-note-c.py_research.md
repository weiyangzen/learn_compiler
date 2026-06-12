# Research: sources/gcc/gcc/testsuite/libgdiagnostics.dg/test-error-with-note-c.py

## Purpose
Checks that `test-error-with-note.c` emits one SARIF result for the primary error plus a related location representing the associated note.

## Important APIs/Data Structures
Uses the autouse `sarif_from_env` pytest fixture pattern from `sarif.py`. The test asserts document metadata, tool name, the single `result`, its primary `locations[0]`, and `relatedLocations[0]` for the note message and note physical location.

## Control Flow
After loading the SARIF document, the test validates schema/version, then navigates into `runs[0]`, then `results[0]`, then compares the main physical location and the related note location against the same source line and range.

## Dependencies
Depends on `pytest`, `sarif.py`, and the grouped error-plus-note output from `test-error-with-note.c`.

## Integration Points
Triggered by the producer C test via `run-sarif-pytest`. It specifically encodes how libgdiagnostics maps diagnostic groups into SARIF `relatedLocations`.

## Risks
The test assumes the note is stored as exactly one related location rather than as a separate result or different relationship model. Changes in note serialization or location deduplication would break the assertions.

## Test/Build Signals
Passing indicates GCC preserved note context in SARIF and attached it to the primary error with correct location/snippet data. Failure usually points to grouping, note serialization, or location-shape regressions.
