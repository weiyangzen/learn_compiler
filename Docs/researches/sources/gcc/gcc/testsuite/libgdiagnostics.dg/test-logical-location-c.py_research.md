# Research: sources/gcc/gcc/testsuite/libgdiagnostics.dg/test-logical-location-c.py

## Purpose
Checks SARIF logical-location encoding for a C producer test, ensuring a result location references a logical location entry and that the run-level logical location table is populated consistently.

## Important APIs/Data Structures
Uses `sarif_from_env` as an autouse fixture. `test_sarif_output_with_logical_location` validates root metadata, tool name, one error result, `location['logicalLocations'][0]`, and `run['logicalLocations'][0]`. It specifically checks `index`, `fullyQualifiedName`, `name`, `decoratedName`, and `kind`.

## Control Flow
The test loads the SARIF document, validates schema/version, descends into the first run and first result, then compares the location-level logical-location reference with the run-level canonical logical-location record.

## Dependencies
Depends on `pytest`, `sarif.py`, and a producer test that emits logical-location metadata into SARIF.

## Integration Points
This file validates a more advanced SARIF feature than the other listed Python tests: cross-referencing logical-location indices. It constrains how libgdiagnostics should populate both per-location references and the run-wide logical location table.

## Risks
The test assumes exactly one logical location and a stable index of `0`. Any future deduplication, parent-child logical-location hierarchy, or ordering change could require test updates.

## Test/Build Signals
Passing indicates that GCC preserves logical symbol context in SARIF beyond raw file coordinates. Failure usually isolates regressions in logical-location emission rather than in ordinary result/message generation.
