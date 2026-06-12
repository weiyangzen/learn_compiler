# Research: sources/cmake/Source/cmCreateTestSourceList.h

## Purpose
Declares the helper function that powers CMake's test-driver source-list generation. It is a narrow interface layer with no state of its own.

## Important APIs/Data Structures
The single API is `cmCreateTestSourceList(std::vector<std::string> const&, cmExecutionStatus&)`. Arguments are passed as raw strings, and status/error reporting is routed through `cmExecutionStatus`.

## Control Flow
Callers provide the already-tokenized command arguments and receive a boolean success result. All parsing, file generation, and makefile mutation happen in the implementation.

## Dependencies
Includes only `<string>`, `<vector>`, and forward-declares `cmExecutionStatus`. This keeps the command declaration lightweight for inclusion by command-registration code.

## Integration Points
This header is consumed by the command implementation layer that exposes `create_test_sourcelist` to listfiles. It forms the contract between command dispatch and the generator logic in the `.cxx` file.

## Risks
Because the interface is intentionally unstructured, every semantic rule is encoded in positional/keyword string parsing in the implementation. That makes argument evolution harder than with a typed parser-backed API.

## Test/Build Signals
Any signature change here would be immediately visible to command glue code at compile time. Functional confidence still depends on command-level tests rather than anything expressed in the header itself.
