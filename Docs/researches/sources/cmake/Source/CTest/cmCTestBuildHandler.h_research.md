# Research: sources/cmake/Source/CTest/cmCTestBuildHandler.h

## Purpose
Declares the main build execution/reporting handler used by `ctest_build` and related dashboard flows.

## Important APIs/Data Structures
- Inherits from `cmCTestGenericHandler`.
- Public entry points: constructor, `ProcessHandler()`, `PopulateCustomVectors()`, `GetTotalErrors()`, `GetTotalWarnings()`.
- Nested types:
  - `cmCTestCompileErrorWarningRex` stores a compiled file/line extraction regex.
  - `cmCTestBuildErrorWarning` stores one classified log finding plus context.
  - `LaunchHelper` and `FragmentCompare` support launcher-mode reporting.
- Private workflow methods: `GetMakeCommand`, `RunMakeCommand`, `ProcessBuffer`, `ProcessSingleLine`, XML emitters, and launched-file predicates.
- State tracks timestamps, regex strings and compiled regexes, processing queues, quotas, context buffers, totals, launcher settings, and log filenames.

## Control Flow
The header exposes a pipeline architecture: gather custom patterns, run the build command, process output into warnings/errors, and emit XML. The split between `GenerateXMLLaunched()` and `GenerateXMLLogScraped()` shows the dual reporting paths depending on whether launcher fragments are enabled.

## Dependencies
- `cmCTestGenericHandler`, `cmProcessOutput`, `cmDuration`, and `cmsys::RegularExpression`.
- Forward declarations for `cmStringReplaceHelper`, `cmXMLWriter`, and `cmCTest`.
- STL containers for context queues and findings.

## Integration Points
- Serves as the concrete handler instantiated by `cmCTestBuildCommand`.
- Depends on broader CTest configuration and dashboard machinery, including custom regex variables and launcher metadata.
- Exposes total error/warning counts for script variables after execution.

## Risks
- The amount of mutable internal state is large, so ordering inside `ProcessHandler()` matters.
- Regex configuration and quotas are embedded in the handler rather than a smaller policy object, which makes interface changes harder.

## Test/Build Signals
Header-level confidence comes from compatibility with `cmCTestGenericHandler` and `cmCTestBuildCommand`. Runtime tests should validate counts, context capture, launcher-mode XML, and custom regex population through `PopulateCustomVectors()`.
