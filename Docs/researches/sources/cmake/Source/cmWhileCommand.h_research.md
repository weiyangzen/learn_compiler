# Research: sources/cmake/Source/cmWhileCommand.h

## Purpose
Declares the front-end entry point for the CMake-language `while()` command.

## Important APIs/Data Structures
- `bool cmWhileCommand(std::vector<cmListFileArgument> const& args, cmExecutionStatus& status);`
- Forward declarations for `cmExecutionStatus` and `cmListFileArgument` keep the header lightweight.

## Control Flow
The API suggests standard CMake command semantics: validate `args`, mutate interpreter state through `status`, and report success or failure as a boolean. The implementation uses this hook to install a function blocker rather than execute a loop body directly.

## Dependencies
- Standard `std::vector`.
- Forward-declared CMake interpreter types.

## Integration Points
This declaration is consumed by the command-registration machinery that maps `while()` in CMake scripts to its implementation function.

## Risks
The header exposes no policy or blocker details, so consumers must rely on the implementation for semantics like deferred execution and error handling. Signature stability matters because command dispatch code expects this exact shape.

## Test/Build Signals
Build coverage is indirect through command registration and interpreter compilation. Functional tests are driven through CMake scripts that exercise `while()`.
