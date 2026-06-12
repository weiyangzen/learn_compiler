# Research: sources/cmake/Source/CTest/cmCTestRunScriptCommand.cxx

## Purpose
This script command implementation exposes `ctest_run_script(...)`, allowing one CTest script to invoke other scripts either in-process or in a new subprocess and optionally capture their return code in a variable.

## Important APIs/Data Structures
- Single command entry point: `cmCTestRunScriptCommand::InitialPass`.
- Recognizes the `NEW_PROCESS` keyword and the `RETURN_VALUE <var>` option.
- Delegates execution to `cmCTestScriptHandler::RunScript`.
- Uses `cmSystemTools::CollapseFullPath` to normalize script paths before dispatch.

## Control Flow
- Validates that at least one argument is present.
- If the first token is `NEW_PROCESS`, it flips `np=true` and shifts parsing.
- It first scans the argument list to discover the optional return-variable name.
- It then scans again, dispatching each non-`RETURN_VALUE` argument as a script to `cmCTestScriptHandler::RunScript`.
- After each run, it writes the integer result to the chosen makefile definition.

## Dependencies
- Depends on `cmCTestScriptHandler`, `cmExecutionStatus`, `cmMakefile`, and `cmSystemTools`.
- Actual script execution semantics live in `cmCTestScriptHandler`.

## Integration Points
- Registered as `ctest_run_script` in script mode.
- Lets larger dashboards compose sub-scripts while choosing process isolation or shared-process evaluation.

## Risks
- The command accepts multiple script paths plus one shared return variable; later scripts overwrite earlier return values in that variable.
- It does not fail fast on sub-script errors by itself; behavior depends on how callers inspect the captured return code.

## Test/Build Signals
- Observable branches include `NEW_PROCESS`, in-process execution, and `RETURN_VALUE` assignment.
- Full-path collapsing is a simple but useful deterministic behavior for script-command tests.
