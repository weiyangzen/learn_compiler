# Research: sources/cmake/Source/cmSarifLog.h

## Purpose
Declares CMake’s SARIF logging model and the helper that writes it to disk.

## Important APIs/data structures
Defines `ResultSeverityLevel`, `SourceFileLocation`, `Result`, `Rule`, `RuleBuilder`, `ResultsLog`, and `LogFileWriter`, plus constants for the project SARIF variable and default path.

## Control flow
The header reveals a layered design: message-to-rule conversion helpers feed `ResultsLog`; `ResultsLog` owns collected results and enabled rules; `LogFileWriter` decides whether and where to persist the log.

## Dependencies
Uses `cm::optional`, JSON value types, and standard containers/functions. `cmake`, `cmListFileBacktrace`, and `MessageType` are forward-declared to keep the interface lightweight.

## Integration points
This API is intended for use by the central CMake diagnostic/reporting pipeline and by run-finalization code that knows the desired output path.

## Risks
The data model includes optional fields and arbitrary JSON properties, which makes forward extension easy but also increases the chance of divergence between declared and serialized behavior. `LogFileWriter`’s destructor side effect is part of the interface contract and can surprise callers if ownership/lifetime is unclear.

## Test/build signals
The presence of a concrete data model and explicit JSON-writing API suggests tests should exercise both structured logging and serialized SARIF output rather than only file existence.
