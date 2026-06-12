# Research: sources/cmake/Source/CTest/cmParseMumpsCoverage.cxx

## Purpose
Implements shared source/package discovery logic for MUMPS-family coverage parsers.

## Important APIs/Data Structures
- `ReadCoverageFile` is the top-level entry point that reads the master coverage file and discovers both coverage data location and source package roots.
- `LoadPackages` scans package directories and fills `RoutineToDirectory` so routines can later be resolved to source files.
- `InitializeMumpsFile` prepares coverage storage for a source file, and `FindMumpsFile` uses the package map to resolve routines.

## Control Flow
- The base implementation reads the overarching coverage descriptor, builds a routine-to-directory index, and then calls the subclass-provided `LoadCoverageData` hook for the actual backend format.
- Source initialization happens before or during subclass parsing so later line-hit writes land in fully sized coverage vectors.

## Dependencies
- Depends on glob/file-stream helpers, `cmCTest`, `cmCTestCoverageHandlerContainer`, and CMake string/system helpers.

## Integration Points
- Acts as the shared substrate for both Cache and GT.M coverage importers.

## Risks
- Incorrect package discovery or stale source trees corrupt every subclass that relies on the `RoutineToDirectory` index.
- The abstract `LoadCoverageData` boundary means callers must understand both base and derived behavior to debug failures.

## Test/Build Signals
- Signals include successful reading of the master coverage file, non-empty routine maps, and downstream coverage vectors populated by derived parsers.
