# Research: sources/cmake/Source/CTest/cmParseCacheCoverage.cxx

## Purpose
Implements Cache/MUMPS coverage parsing on top of the shared MUMPS coverage base class.

## Important APIs/Data Structures
- `LoadCoverageData` scans a directory of Cache coverage artifacts and feeds each file into `ReadCMCovFile`.
- `ReadCMCovFile` interprets the Cache-specific coverage format and merges counts into the shared coverage container.
- `RemoveUnCoveredFiles` prunes files that ended up with no meaningful executable-line coverage.

## Control Flow
- The implementation walks the coverage directory, selects the relevant `.cmcov`-style files, parses them, and updates per-file line vectors.
- After ingestion it removes entries that were discovered but never marked covered so downstream reports are less noisy.

## Dependencies
- Depends on the MUMPS coverage base class, `cmsys::Directory`, `cmsys::FStream`, `cmCTest`, `cmCTestCoverageHandlerContainer`, and CMake string/system helpers.

## Integration Points
- This parser is selected by the coverage handler for Cache-specific test suites where source discovery and coverage-file discovery are MUMPS-oriented.

## Risks
- Parsing depends on exact line format and on correct routine-to-file mapping inherited from the MUMPS base class.
- Pruning uncovered files can hide mapping errors if the real problem is source-location discovery rather than lack of execution.

## Test/Build Signals
- Signals include successful directory load, explicit CTest logging on malformed data, and a cleaned coverage container with only meaningful Cache file entries.
