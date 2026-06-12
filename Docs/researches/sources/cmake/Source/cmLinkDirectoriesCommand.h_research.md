# Research: sources/cmake/Source/cmLinkDirectoriesCommand.h

## Purpose
Declares the `link_directories()` command handler.

## Important APIs/Data Structures
- `bool cmLinkDirectoriesCommand(std::vector<std::string> const& args, cmExecutionStatus& status);`

## Control Flow
The header exposes the standard command-handler signature used by the CMake dispatcher.

## Dependencies
Depends on `<string>`, `<vector>`, and forward-declares `cmExecutionStatus`.

## Integration Points
It is part of the CMake language command layer and feeds link-directory state into makefile/generator internals.

## Risks
All behavior is positional and string-driven.

## Test/Build Signals
Testing should focus on parser semantics and makefile state mutation.
