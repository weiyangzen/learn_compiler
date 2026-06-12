# Research: sources/cmake/Source/cmFunctionCommand.cxx

## Purpose
Implements user-defined CMake `function()` blocks by capturing their bodies, registering them as scripted commands, and executing them later with function-local variables, argument variables, policy snapshots, and diagnostics state.

## Important APIs/Data Structures
- `cmFunctionHelperCommand::operator()` is the runtime body executor for a defined function.
- `cmFunctionFunctionBlocker` captures the parsed `function() ... endfunction()` block and converts it into a callable command.
- Standard function variables are materialized here: `ARGC`, `ARGV`, `ARGN`, `ARGV0..N`, and `CMAKE_CURRENT_FUNCTION*`.
- `cmMakefile::FunctionPushPop` manages function scope lifetime and policy/diagnostic restoration.

## Control Flow
- `cmFunctionCommand` validates that a function name exists, creates a `cmFunctionFunctionBlocker`, copies the raw declaration arguments, and installs the blocker into the makefile.
- When the matching `endfunction()` is reached, the blocker's `Replay` method builds a `cmFunctionHelperCommand`, snapshots current policies/diagnostics, and registers the new scripted command in global state via `AddScriptedCommand`.
- Later, calling the defined function enters `cmFunctionHelperCommand::operator()`, expands invocation arguments, checks arity against formal parameters, opens a new function scope, populates ARGC/ARGV/ARGN and formal parameters, then executes the recorded body command-by-command.
- Nested errors mark the outer status as a nested error without duplicating stack traces; `return()` raises scope variables back to the caller, and explicit exit codes propagate outward.

## Dependencies
- Uses `cmFunctionBlocker`, `cmExecutionStatus`, `cmMakefile`, `cmState`, `cmPolicies`, `cmDiagnostics`, `cmList`, and backtrace support.
- Depends on `cmSystemTools` only for deriving `CMAKE_CURRENT_FUNCTION_LIST_DIR`.

## Integration Points
- Implements the language-level `function()` construct used broadly across CMake scripts.
- Registers scripted commands in `cmState`, so later dispatch of the function name routes back into the captured helper object.
- Interacts with `return()` scope propagation and command tracing/error reporting through `cmExecutionStatus` and makefile state.

## Risks
- Function scope setup is delicate: argument variables, formal parameters, and current-function metadata must be restored implicitly by `FunctionPushPop`.
- Arity checking only enforces a minimum count, so changes to argument handling can impact compatibility with variadic-style functions.
- Mis-handling nested errors or `return()` could corrupt call-stack behavior or scope propagation.

## Test/Build Signals
- Tests should cover definition-time argument validation, body capture, ARGC/ARGV/ARGN contents, nested function calls, `return(PROPAGATE)`, and policy/diagnostic snapshot restoration.
- Build sensitivity is moderate because it touches command registration and execution core paths.
