# Research: sources/cmake/Tests/RunCMake/FileAPI/codemodel-v2-data/directories/interface.json

## Purpose
This JSON file is static expectation data for the `FileAPI` tests, specifically a baseline object consumed by a Python checker. It documents the directory-level codemodel shape that the test expects CMake to produce.

## Important APIs/Data Structures
The important data structures are JSON objects and arrays with stable keys that mirror the file API schema or the checker’s bespoke expectations. There is no executable API surface; the schema is the interface.

## Control Flow
There is no control flow inside the file. Instead, a checker loads the JSON, walks its keys and values, and compares them against generated reply files. The stored payload begins as: { "source": "^interface$", "build": "^interface$", "parentSource": "^\\.$", "childSources": null, "targetIds": [ "^ALL_BUILD::@25b7fa8ea00134654b85$", "^ZERO_CHECK::@25b7fa8ea00134654b85$", "^iface_srcs::@25b7fa8ea00134654b85$" ], "abstr...

## Dependencies
The main dependency is the checker that interprets this schema fragment, typically `sources/cmake/Tests/RunCMake/FileAPI/codemodel-v2-check.py` within the listed subset. It also implicitly depends on CMake generating reply JSON that uses the same field names and semantics.

## Integration Points
Integration happens when a Python validation script reads this file as golden data and maps it onto a live reply file. Related baselines in the same directory are none within the listed subset.

## Risks
Static JSON baselines go stale when file API minor versions, installer metadata, directory graphs, or filename conventions evolve. Because the checks are structural, missing or extra keys are usually fatal.

## Test/Build Signals
The test signal is indirect: the report matters only if the checker can successfully compare the generated reply against this baseline without mismatches.
