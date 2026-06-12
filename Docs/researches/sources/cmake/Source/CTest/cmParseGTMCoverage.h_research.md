# Research: sources/cmake/Source/CTest/cmParseGTMCoverage.h

## Purpose
Declares the GT.M-specific subclass of the shared MUMPS coverage parser.

## Important APIs/Data Structures
- Overrides `LoadCoverageData` and declares GT.M-specific helpers `ReadMCovFile`, `FindFunctionInMumpsFile`, and `ParseMCOVLine`.
- Inheritance from `cmParseMumpsCoverage` communicates that package discovery and routine lookup are shared with other MUMPS backends.

## Control Flow
- The expected flow is base-class source/package discovery first, then subclass-specific parsing of GT.M coverage files.

## Dependencies
- Depends on the base MUMPS coverage parser and forward declarations for the shared coverage types.

## Integration Points
- Integrated under the coverage handler as the GT.M format implementation.

## Risks
- Correctness depends on stable GT.M coverage-line syntax and reliable function-to-line discovery in source files.

## Test/Build Signals
- Signal is whether GT.M coverage files can be imported without losing function/line mapping fidelity.
