# Research: sources/cmake/Source/CTest/cmParseDelphiCoverage.cxx

## Purpose
Implements coverage import for Delphi Code Coverage HTML output.

## Important APIs/Data Structures
- `LoadCoverageData` is the high-level entry point that gathers relevant report files from one or more directories.
- `ReadDelphiHTML` and `ReadHTMLFile` handle top-level report traversal and individual HTML-file parsing through the nested `HTMLParser`.
- The implementation uses globbing and source-file initialization to map HTML-derived counts back into the shared coverage container.

## Control Flow
- The loader discovers HTML coverage reports, often recursively, and iterates them in a deterministic pass.
- Each file is parsed to recover source names and execution counts, then per-line coverage is attached to the corresponding Delphi/Pascal source file.

## Dependencies
- Depends on `cmsys::Glob`, `cmsys::FStream`, `cmCTest`, `cmCTestCoverageHandlerContainer`, and `cmSystemTools`.

## Integration Points
- This parser plugs into the coverage handler for Delphi ecosystems where coverage is produced as HTML instead of XML or plain text.

## Risks
- HTML parsing is brittle compared with structured XML/JSON formats, so cosmetic upstream changes can break extraction.
- Recursive file discovery can pick up unintended reports if directory layout is noisy.

## Test/Build Signals
- Signals include successful file discovery and parse completion, plus CTest log messages when a report cannot be interpreted.
