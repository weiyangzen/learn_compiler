# Research: sources/cmake/Source/CTest/cmParseMumpsCoverage.h

## Purpose
Declares the abstract base class for MUMPS-family coverage importers.

## Important APIs/Data Structures
- `ReadCoverageFile` is the shared public entry point for coverage-file discovery and source-package indexing.
- Protected members `LoadCoverageData`, `LoadPackages`, `InitializeMumpsFile`, and `FindMumpsFile` define the extension surface used by format-specific subclasses.
- `RoutineToDirectory`, `Coverage`, and `CTest` are the shared state every subclass relies on.

## Control Flow
- Subclasses inherit the common discovery workflow and only implement format-specific loading for the located coverage directory or files.

## Dependencies
- Depends on forward declarations and standard map/string support.

## Integration Points
- Integrated as the common base for `cmParseCacheCoverage` and `cmParseGTMCoverage`.

## Risks
- This header encodes the assumption that routine names can be mapped through a directory index; backends that violate that model will need deeper refactoring.
- Shared mutable state means subclass sequencing matters.

## Test/Build Signals
- Signal is mostly inherited from the derived parsers’ ability to import coverage after the common discovery phase succeeds.
