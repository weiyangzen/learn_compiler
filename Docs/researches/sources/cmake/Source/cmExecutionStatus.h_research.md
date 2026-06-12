# Research: sources/cmake/Source/cmExecutionStatus.h

## Purpose
Defines the per-command execution state object used by CMake command implementations. It centralizes command error text, flow-control flags, return variables, and an optional exit code while preserving access to the current `cmMakefile`.

## Important APIs/data structures
- Stores a `cmMakefile&`, error string, boolean flags for return/break/continue/nested-error, optional exit code, and return-variable names.
- Key mutators: `SetError`, `SetReturnInvoked`, `SetBreakInvoked`, `SetContinueInvoked`, `SetNestedError`, `SetExitCode`, `CleanExitCode`.
- Key queries: `GetMakefile`, `GetError`, `GetReturnInvoked`, `GetReturnVariables`, `GetBreakInvoked`, `GetContinueInvoked`, `GetNestedError`, `HasExitCode`, `GetExitCode`.

## Control flow
- The constructor seeds the object with a makefile reference and a default `"unknown error."` message.
- Flow-control setters mutate state without throwing, so the interpreter can react after a command returns.
- `SetReturnInvoked(std::vector<std::string>)` both records variables and flips the return flag atomically.

## Dependencies
- Uses `cm::optional<int>` for exit-code tracking.
- Depends on `cmMakefile` only by forward declaration because it stores a reference.

## Integration points
- Shared by command entry points such as `cmExecuteProcessCommand` and `cmExportCommand`.
- Encodes language-level control flow (`return`, `break`, `continue`) for the script executor.

## Risks
- Flags are sticky until cleared by higher-level orchestration; misuse can leak state across command handling.
- `GetExitCode()` defaults to `-1` when unset, so callers must prefer `HasExitCode()` when that distinction matters.

## Test/build signals
- The header is self-contained and inline-heavy, so compile coverage matters more than runtime unit isolation.
- Its API shape clearly supports interpreter regression tests for flow-control propagation and nested error reporting.
