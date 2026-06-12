# Research: sources/cmake/Source/cmContinueCommand.h

## Purpose
Declares the CMake `continue()` command entrypoint and documents its intent as loop-control flow.

## Important APIs And Data Structures
The single API is `cmContinueCommand(std::vector<std::string> const& args, cmExecutionStatus& status)`. The comment clarifies that it continues from an enclosing `foreach` or `while` loop, which is the only semantic contract exposed here.

## Control Flow
The header indicates a command-function pattern with no persistent state. All behavior is deferred to the implementation and mediated through `cmExecutionStatus`.

## Dependencies
It includes only standard string/vector headers and forward-declares `cmExecutionStatus`, keeping registration lightweight.

## Integration Points
This function plugs into the interpreter command table and depends on the execution-status object to communicate loop-control effects back to the script engine.

## Risks
The header-level contract is narrow, so misuse details and error semantics are not visible until runtime. Any change to how loop continuation is represented has to preserve this stable command signature.

## Test/Build Signals
The declaration is simple enough that build-time validation is mostly about symbol visibility and linkage. Behavioral tests need to exercise loop and non-loop contexts through the implementation.
