# Research: sources/cmake/Source/CTest/cmParseBlanketJSCoverage.cxx

## Purpose
Implements parsing of Blanket.js/Mocha JSON coverage output into the CTest coverage container.

## Important APIs/Data Structures
- `cmParseBlanketJSCoverage::LoadCoverageData` is the top-level ingestion entry point for one or more JSON files.
- `ReadJSONFile` opens a coverage file, delegates tokenization to the nested `JSONParser`, and transfers parsed coverage counts into `Coverage.TotalCoverage`.
- The nested parser class encapsulates JSON-specific extraction rather than reusing a general JSON library.

## Control Flow
- The parser iterates the requested coverage files, logging failures and reading each JSON payload in turn.
- Per-file parsing normalizes or slices file/path fields from the JSON structure and then appends line-coverage data into the shared coverage container.

## Dependencies
- Depends on `cmsys::FStream`, `cmCTest`, `cmCTestCoverageHandlerContainer`, and `cmSystemTools`.

## Integration Points
- Used by the coverage handler when the selected coverage format is Blanket.js style JavaScript coverage rather than native C/C++ gcov data.

## Risks
- Coverage parsing is format-sensitive; upstream JSON schema changes or path-format changes can silently degrade mapping into source files.
- Because it writes directly into the shared coverage container, partial parses can leave mixed state if callers do not isolate failures.

## Test/Build Signals
- Signals are parser success/failure returns and CTest optional logging during file loading, plus the resulting population of coverage vectors for JavaScript sources.
