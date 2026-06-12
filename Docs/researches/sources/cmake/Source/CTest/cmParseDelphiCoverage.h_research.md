# Research: sources/cmake/Source/CTest/cmParseDelphiCoverage.h

## Purpose
Declares the Delphi coverage parser wrapper used by CTest coverage handling.

## Important APIs/Data Structures
- The public API covers batch loading via `LoadCoverageData` plus direct HTML helpers `ReadDelphiHTML` and `ReadHTMLFile`.
- The nested `HTMLParser` and stored `Coverage`/`CTest` references show the class’s role as a format adapter rather than a standalone coverage model.

## Control Flow
- Callers typically hand it discovered coverage files or directories and let the implementation populate the shared line-coverage container.

## Dependencies
- Depends on forward declarations and standard string/vector types.

## Integration Points
- Integrated under the external-coverage import path in `cmCTestCoverageHandler`.

## Risks
- Because the input format is HTML, the implementation must compensate for weak structure and variation across report generators or versions.

## Test/Build Signals
- Signal comes from whether HTML coverage reports can be turned into valid source-file coverage in later dashboard output.
