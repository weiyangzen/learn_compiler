# Research: sources/cmake/Source/cmTryRunCommand.h

## Purpose
Declares the `try_run()` command entry point used by the CMake command dispatcher.

## Important APIs/Data Structures
The only exported API is `bool cmTryRunCommand(std::vector<std::string> const& args, cmExecutionStatus& status);`. The header keeps the surface minimal and relies on `cmExecutionStatus` as the execution context.

## Control Flow
There is no control flow in the header itself. Its role is to bind the CMake-language command implementation in `cmTryRunCommand.cxx` into the larger command table.

## Dependencies
Includes `cmConfigure.h`, `<string>`, and `<vector>`, and forward-declares `cmExecutionStatus`. That keeps consumers from pulling in the full execution-status definition unless they need the implementation.

## Integration Points
Any translation unit registering or invoking the `try_run` command includes this header. The implementation file supplies the compile-and-run behavior via `cmCoreTryCompile`.

## Risks
The contract is intentionally thin, so most risk is in drift between declaration and implementation. Signature changes would ripple into the command registry and any tests that bind command functions directly.

## Test/Build Signals
This header is lightweight and bootstrap-safe. Its main build signal is successful inclusion without bringing in unnecessary dependencies.
