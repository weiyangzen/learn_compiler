# Research: sources/cmake/Source/CTest/cmCTestCoverageCommand.cxx

## Purpose
Implements the `ctest_coverage(...)` script command. It prepares a `cmCTestCoverageHandler`, imports coverage-tool settings from CMake variables, optionally filters by labels, and lets the generic handler-command framework execute coverage collection.

## Important APIs/Data Structures
- `InitializeHandler(...)` creates and configures `cmCTestCoverageHandler`.
- `InitialPass(...)` parses an optional `LABELS` argument into `CoverageArguments`.
- `CoverageArguments` carries `Labels` as an optional maybe-empty string vector.

## Control Flow
`InitialPass()` parses arguments and delegates to the inherited `ExecuteHandlerCommand()` flow. `InitializeHandler()` reads `CTEST_COVERAGE_COMMAND` and `CTEST_COVERAGE_EXTRA_FLAGS` into CTest configuration, constructs a coverage handler, applies a label filter if `LABELS` was supplied, sets quiet mode, and returns the handler for execution.

## Dependencies
- `cmCTestCoverageHandler` and `cmCTestGenericHandler`.
- `cmArgumentParser` and `cmExecutionStatus`.
- `cmMakefile` and `cmCTest` configuration plumbing.

## Integration Points
- Bridges the script command to the generic coverage handler implementation.
- Reads script variables and passes label-based filtering down to the coverage handler.
- Uses the same handler-command base infrastructure as build/configure commands.

## Risks
- The implementation is thin, so most behavior depends on downstream handler expectations; mismatches in configuration key names would surface late.
- Label filtering converts directly into a `std::set`, which removes duplicates and ordering; that is probably intended but should be understood by callers.

## Test/Build Signals
Important signals are correct propagation of coverage command/flags, label-filtered coverage selection, and successful handler initialization through the generic command framework. Script-level tests should cover absent and empty label lists.
