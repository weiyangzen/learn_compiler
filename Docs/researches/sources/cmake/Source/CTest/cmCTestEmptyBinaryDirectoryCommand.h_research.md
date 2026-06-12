# Research: sources/cmake/Source/CTest/cmCTestEmptyBinaryDirectoryCommand.h

## Purpose
Declares the script command entry point for emptying a CTest binary directory.

## Important APIs/Data Structures
The only API is `cmCTestEmptyBinaryDirectoryCommand(std::vector<std::string> const&, cmExecutionStatus&)`. It takes already-tokenized command arguments and the mutable execution-status object used across CMake command implementations.

## Control Flow
The free-function signature indicates a direct command callback model rather than a handler class. The boolean return value and status parameter follow the same command contract used throughout CMake script execution.

## Dependencies
The header only needs standard string/vector headers and a forward declaration of `cmExecutionStatus`.

## Integration Points
This declaration allows the command to be registered into the CTest scripting command table without exposing any internal deletion helpers.

## Risks
There is no type-level indication that the command is destructive; callers rely entirely on command naming and implementation behavior.

## Test/Build Signals
Compilation depends only on signature consistency with the implementation and the command-registration site. Runtime validation must come from invoking the command on controlled directory fixtures.
