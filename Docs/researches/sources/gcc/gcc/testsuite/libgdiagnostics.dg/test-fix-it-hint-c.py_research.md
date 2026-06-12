# Research: sources/gcc/gcc/testsuite/libgdiagnostics.dg/test-fix-it-hint-c.py

## Purpose
Validates the SARIF representation of a diagnostic carrying a fix-it hint from `test-fix-it-hint.c`.

## Important APIs/Data Structures
Uses the standard autouse `sarif_from_env` fixture. The test asserts root metadata, tool name, the sole error result, its physical location, and the `fixes[0]` object including `description`, `artifactChanges`, `replacements`, `deletedRegion`, and `insertedContent`.

## Control Flow
The test loads the SARIF document, walks to `runs[0].results[0]`, validates the error message and source range, then descends into the single fix object and confirms the replacement exactly rewrites `colour` to `color`.

## Dependencies
Depends on `pytest`, `sarif.py`, and the SARIF emitted by `test-fix-it-hint.c`.

## Integration Points
Runs via a dg-final pytest hook from the producer C test. It defines the suite’s expected mapping from libgdiagnostics fix-it hints to SARIF `fixes` and `artifactChanges`.

## Risks
The assertions are sensitive to off-by-one range calculations, replacement region semantics, and whether libgdiagnostics chooses to model fixes as one replacement versus multiple smaller changes.

## Test/Build Signals
Passing means GCC emits not only an error and location but also a machine-applicable fix in SARIF. Failure usually isolates regressions in fix serialization rather than ordinary diagnostic messaging.
