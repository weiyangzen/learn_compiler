# Research: sources/cmake/Source/cmExportCommand.h

## Purpose
Declares the `export()` command entry point used by the CMake command dispatcher.

## Important APIs/data structures
- Single public API: `bool cmExportCommand(std::vector<std::string> const& args, cmExecutionStatus& status)`.

## Control flow
- The header itself contains no branching; it simply exposes the dispatcher implemented in the `.cxx`.
- All subcommand parsing and exporter construction are delegated to the implementation.

## Dependencies
- Uses `std::vector<std::string>` and forward-declares `cmExecutionStatus`.

## Integration points
- Connected to the command-registration layer of the CMake interpreter.
- `cmExecutionStatus` provides the shared status/makefile channel for all `export()` submodes.

## Risks
- The declaration is minimal, so API drift would manifest only as compile/link failures.
- Because many submodes live behind this single function, callers get no static type signal about which export mode is being exercised.

## Test/build signals
- Meaningful tests are command-level and implementation-driven rather than header-driven.
- Link/build integrity is the main direct signal from this file.
