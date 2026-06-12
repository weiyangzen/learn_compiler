# Research: sources/cmake/Source/CTest/cmParseGTMCoverage.cxx

## Purpose
Implements GT.M MUMPS coverage parsing on top of the shared MUMPS coverage base class.

## Important APIs/Data Structures
- `LoadCoverageData` scans the GT.M coverage directory and dispatches each `.mcov`-style file to `ReadMCovFile`.
- `ParseMCOVLine` decodes a single coverage record into routine, function, line number, and hit count.
- `FindFunctionInMumpsFile` maps a routine/function pair back to a line offset in the source file before coverage is stored.

## Control Flow
- The loader iterates GT.M coverage files, parses line records, resolves routines to source files, and applies hit counts to the shared coverage vectors.
- Function-level records may require a source scan to turn a function name into the correct physical line offset before final line numbers are computed.

## Dependencies
- Depends on the MUMPS coverage base class, directory/file-stream helpers, and standard CTest coverage infrastructure.

## Integration Points
- Used when GT.M-generated coverage needs to be imported into the generic CTest/CDash coverage pipeline.

## Risks
- Source mapping is the hardest part: routine names, function names, and file layout all need to align with the package map built by the base class.
- Malformed `.mcov` lines or stale source trees can quietly skew line attribution.

## Test/Build Signals
- Signals include successful directory traversal, parse success for individual `.mcov` files, and populated per-line hit vectors for GT.M sources.
