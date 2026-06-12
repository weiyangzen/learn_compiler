# Research: sources/cmake/Source/cmContinueCommand.cxx

## Purpose
Implements the `continue()` command used inside CMake `foreach()` and `while()` loop bodies.

## Important APIs And Data Structures
The file exposes a single entrypoint, `cmContinueCommand(std::vector<std::string> const&, cmExecutionStatus&)`. It uses the current `cmMakefile` from `cmExecutionStatus` to validate loop context and mark continuation state through `SetContinueInvoked()`.

## Control Flow
The function first verifies that execution is currently inside a loop block via `IsLoopBlock()`. If not, it emits a fatal error and marks a global fatal condition. If loop context is valid, it sets the continue flag on the execution status, then checks that no arguments were supplied. Extra arguments are also reported as fatal errors, but the function still returns `true` because command dispatch has already been told to abort through fatal state and status flags.

## Dependencies
It depends on `cmExecutionStatus`, `cmMakefile`, `cmMessageType`, and `cmSystemTools`.

## Integration Points
This is a control-flow command wired into CMake script execution. Its main integration is with the execution-status object, which likely causes enclosing loop execution to skip the rest of the current iteration once the command is observed.

## Risks
The function returns `true` even on fatal misuse, relying on side effects in `cmExecutionStatus` and `cmSystemTools::SetFatalErrorOccurred()` to stop normal execution. That is consistent with CMake command semantics but easy to misread if treated like a conventional success/failure return.

## Test/Build Signals
Observable runtime signals are clear: misuse outside a loop or with any argument triggers fatal diagnostics, while valid use sets the continue state without additional output. Compile-time surface is tiny.
