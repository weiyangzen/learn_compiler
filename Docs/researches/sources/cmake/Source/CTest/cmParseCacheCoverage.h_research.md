# Research: sources/cmake/Source/CTest/cmParseCacheCoverage.h

## Purpose
Declares the Cache-specific subclass of the generic MUMPS coverage parser.

## Important APIs/Data Structures
- The subclass overrides `LoadCoverageData` and adds helper hooks `RemoveUnCoveredFiles` and `ReadCMCovFile` for the Cache coverage format.
- Inheritance from `cmParseMumpsCoverage` signals that source-tree/package discovery is shared with other MUMPS coverage backends.

## Control Flow
- Callers use the base-class `ReadCoverageFile` path to discover package roots, then this subclass handles the actual format-specific coverage directory contents.

## Dependencies
- Depends on the shared MUMPS coverage header and forward declarations for CTest coverage types.

## Integration Points
- Integrated with the coverage handler as the loader for Cache-produced MUMPS coverage artifacts.

## Risks
- A lot of behavior is inherited, so understanding failures often requires following both the base class and this subclass.
- Source-to-routine mapping errors will manifest here as missing or pruned file coverage.

## Test/Build Signals
- Signals are inherited from the base workflow plus this subclass’s ability to parse individual Cache coverage files cleanly.
