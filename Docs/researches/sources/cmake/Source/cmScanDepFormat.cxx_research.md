# Research: sources/cmake/Source/cmScanDepFormat.cxx

## Purpose
Implements parsing and writing of the P1689 JSON dependency-scan format used by `cmake_ninja_dyndep`.

## Important APIs/data structures
Exports `cmScanDepFormat_P1689_Parse` and `cmScanDepFormat_P1689_Write`. Internal helpers `ParseFilename` and `EncodeFilename` normalize blob/filename handling. Data is marshaled through `cmScanDepInfo` and `cmSourceReqInfo`.

## Control flow
Parsing loads JSON from disk, validates version and shape, reads optional work-directory context, then fills `PrimaryOutput`, `ExtraOutputs`, `Provides`, and `Requires` with per-field validation and path absolutization when needed. Writing performs the reverse transformation, emitting a single-rule JSON object and serializing it through `cmGeneratedFileStream`.

## Dependencies
Uses JsonCPP reader/writer types, `cmsys::ifstream`, `cmGeneratedFileStream`, `cmSystemTools`, and `cmStringAlgorithms`.

## Integration points
This code sits between external dependency-scanner JSON artifacts and CMake’s internal dependency graph representation for module-aware Ninja generation.

## Risks
Validation is strict and error strings are emitted directly through `cmSystemTools::Error`, so malformed input fails hard. The parser assumes exactly one rule entry. The JSON filename encoder manually escapes control characters and special JSON bytes, making correctness here important for interoperability.

## Test/build signals
The explicit field-by-field validation branches imply strong value in round-trip tests, malformed-input tests, and coverage for each `lookup-method` variant and work-directory-relative path case.
