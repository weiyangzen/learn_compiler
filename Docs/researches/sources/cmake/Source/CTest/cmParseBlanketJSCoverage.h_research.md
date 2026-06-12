# Research: sources/cmake/Source/CTest/cmParseBlanketJSCoverage.h

## Purpose
Declares the Blanket.js coverage parser wrapper used by CTest coverage handling.

## Important APIs/Data Structures
- The public API is intentionally small: construct with a coverage container and `cmCTest` pointer, then call `LoadCoverageData` or `ReadJSONFile`.
- The nested `JSONParser` type and stored `Coverage`/`CTest` references show that this class is a thin format adapter rather than a general-purpose coverage model.

## Control Flow
- Callers hand the parser a list of JSON files, and the implementation populates the shared coverage container in place.

## Dependencies
- Depends only on forward declarations plus `std::string`/`std::vector` in the interface.

## Integration Points
- Integrated with `cmCTestCoverageHandler` as one of several format-specific loaders.

## Risks
- The narrow interface means most validation lives in the implementation; callers receive only a success/failure aggregate.
- Shared-container mutation means sequencing with other coverage loaders matters.

## Test/Build Signals
- Test/build signal is the ability of the paired implementation to ingest Blanket.js coverage files and populate coverage data for later dashboard output.
