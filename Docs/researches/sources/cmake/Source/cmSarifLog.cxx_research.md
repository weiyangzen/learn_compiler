# Research: sources/cmake/Source/cmSarifLog.cxx

## Purpose
Implements SARIF result accumulation and file writing for CMake diagnostics.

## Important APIs/data structures
Main types are `cmSarif::ResultsLog`, `Rule`, `SourceFileLocation`, `Result`, and `LogFileWriter`. The implementation initializes known rule metadata, maps `MessageType` values to SARIF severity/rule IDs, serializes JSON, and conditionally writes logs to disk.

## Control flow
`ResultsLog` construction seeds known CMake rule descriptors. `Log` optionally enables rule metadata and appends a result chronologically. `LogMessage` converts a CMake message plus backtrace into a SARIF `Result`. `WriteJson` assembles the SARIF schema, tool metadata, enabled rules, and results. `LogFileWriter` validates or creates the destination path, writes on demand in `TryWrite`, and also attempts a final write from its destructor if the configured condition evaluates true.

## Dependencies
Uses `Json::Value` and `Json::StreamWriter`, `cmsys::ofstream`, `cmListFileBacktrace`/`cmListFileContext`, `cmMessageType`, `cmState`, `cmValue`, `cmSystemTools`, `cmVersionConfig`, and `cmake`.

## Integration points
Integrates with the broader `cmake` run through `ConfigureForCMakeRun`, which honors the explicit SARIF output path and the `CMAKE_EXPORT_SARIF` cache variable in project mode.

## Risks
Destructor-driven file output means failures can surface late in object lifetime. `WriteJson` currently does not merge `Result::AdditionalProperties` into the emitted JSON even though the data model says it should, which is a notable contract gap visible directly in this file. Rule indices depend on order of first use, so output is deterministic only relative to logging order.

## Test/build signals
The code is structured around JSON output contracts and configuration conditions, so useful verification signals are serialized schema shape, rule-index stability by log order, invalid-path handling, and enablement via both CLI and cache variable.
