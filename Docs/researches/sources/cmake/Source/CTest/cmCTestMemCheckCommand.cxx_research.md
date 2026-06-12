# Research: sources/cmake/Source/CTest/cmCTestMemCheckCommand.cxx

## Purpose
Implements the `ctest_memcheck` command wrapper that parses memcheck-specific arguments, constructs the concrete memcheck handler, and exposes the aggregated defect count back to the CMake script environment.

## Important APIs/Data Structures
Key methods are `InitializeActualHandler(...)`, `ProcessAdditionalValues(...)`, and `InitialPass(...)`. The implementation works with `MemCheckArguments`, which extends the generic test-command arguments with `DEFECT_COUNT`.

## Control Flow
`InitialPass()` builds a parser that adds `DEFECT_COUNT` on top of the shared test-command options, then routes execution through the inherited `Invoke(...)` / `ExecuteHandlerCommand(...)` path. Handler initialization creates `cmCTestMemCheckHandler`, pushes memory-check related CTest configuration values from the makefile into the `cmCTest` object, and applies quiet mode. After the handler runs, `ProcessAdditionalValues()` reads `GetDefectCount()` and defines the requested output variable.

## Dependencies
Depends on `cmCTestMemCheckHandler`, `cmCTestTestHandler`, `cmCTest`, `cmMakefile`, `cmExecutionStatus`, and the shared argument parser infrastructure.

## Integration Points
This file is the command-layer entry point for the larger memcheck handler. It bridges script variables such as `CTEST_MEMORYCHECK_COMMAND`, `CTEST_MEMORYCHECK_TYPE`, and `CTEST_MEMORYCHECK_SUPPRESSIONS_FILE` into the runtime handler.

## Risks
The command trusts that the generic handler path has already established build/test context correctly. If new memcheck settings are added but not forwarded here, the runtime handler will silently miss them because it reads from `cmCTest` configuration rather than from the command arguments directly.

## Test/Build Signals
Runtime validation includes correct handler selection, populated `DEFECT_COUNT`, and successful forwarding of memory-check configuration. Build health depends on staying consistent with the shared `cmCTestTestCommand` interface.
