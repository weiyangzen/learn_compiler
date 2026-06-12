# Research: sources/cmake/Source/cmMarkAsAdvancedCommand.h

## Purpose
Declares the `mark_as_advanced` command entry point used by the CMake interpreter.

## Important APIs/data structures
- Single API: `bool cmMarkAsAdvancedCommand(std::vector<std::string> const& args, cmExecutionStatus& status);`
- Input model is the standard CMake-command shape: tokenized arguments plus mutable execution status.

## Control flow
- The header exposes no helper types, so all parsing and policy handling live in the implementation.
- Returning `bool` indicates the command follows the usual success/failure contract used by built-in CMake commands.

## Dependencies
- Forward-declares `cmExecutionStatus`.
- Includes only basic STL containers and `cmConfigure.h`.

## Integration points
- Registered elsewhere in the command table and invoked by the interpreter when `mark_as_advanced(...)` appears in project code.

## Risks
- The narrow declaration hides policy-sensitive behavior; callers only see a generic command signature.

## Test/build signals
- Build signals are minimal: the declaration must match the registration site and implementation signature.
- Runtime tests should focus on command argument parsing and cache-property mutation semantics.
