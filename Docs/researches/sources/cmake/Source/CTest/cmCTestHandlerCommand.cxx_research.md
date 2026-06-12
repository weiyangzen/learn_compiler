# Research: sources/cmake/Source/CTest/cmCTestHandlerCommand.cxx

## Purpose
Implements the shared command-layer workflow for `ctest_*` commands that instantiate a handler, configure CTest directories/options, run the handler, and optionally capture CMake error state.

## Important APIs/Data Structures
The main methods are `InvokeImpl(...)` and `ExecuteHandlerCommand(...)`. The local RAII helper `SaveRestoreErrorState` snapshots and conditionally restores the process-wide `cmSystemTools` error flag when `CAPTURE_CMAKE_ERROR` is used.

## Control Flow
`InvokeImpl()` checks parser errors, rejects duplicate keyword use and unknown arguments, then runs the supplied handler lambda. If `CAPTURE_CMAKE_ERROR` is requested, it writes `0` or `-1` into the requested variable instead of propagating command failure directly. `ExecuteHandlerCommand()` validates arguments, sets source/build/change-id configuration on the `cmCTest` instance, creates the concrete handler through `InitializeHandler`, applies append/submit-index/CMake-instance settings, changes into the build directory, runs `handler->ProcessHandler()`, stores `RETURN_VALUE` if requested, and lets derived command classes publish additional outputs.

## Dependencies
Depends on `cmCTest`, `cmCTestGenericHandler`, `cmExecutionStatus`, `cmMakefile`, `cmWorkingDirectory`, `cmSystemTools`, and parser support types from the corresponding header.

## Integration Points
This file is the glue between command parsing and handler execution. Specialized commands such as memcheck inherit this base behavior and override only argument checks, handler construction, and any extra returned values.

## Risks
The command logic mutates global `cmCTest` configuration and process error state, so reuse ordering matters. The choice to return `true` when `CAPTURE_CMAKE_ERROR` is set can mask operational failure unless callers inspect the output variable.

## Test/Build Signals
Validation comes from command-level behavior: correct variable outputs, directory selection, handler invocation, and preserved error-state semantics. Build coupling is moderate because this file sits underneath many `ctest_*` commands.
