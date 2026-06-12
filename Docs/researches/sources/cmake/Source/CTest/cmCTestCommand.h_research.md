# Research: sources/cmake/Source/CTest/cmCTestCommand.h

## Purpose
Declares the abstract base class for commands added to the CTest script handler.

## Important APIs/Data Structures
- Constructor stores `cmCTest*`.
- Virtual destructor and copy operations are defaulted.
- `operator()(std::vector<cmListFileArgument> const&, cmExecutionStatus&) const` is the callable entry point.
- Pure virtual `InitialPass(std::vector<std::string> const&, cmExecutionStatus&) const` defines the subclass contract.
- Protected member `cmCTest* CTest`.

## Control Flow
The interface enforces a two-stage command model: generic argument expansion in the non-virtual call operator, followed by subclass-specific handling in `InitialPass()`. This mirrors the CMake command pattern used elsewhere in the codebase.

## Dependencies
- Forward declarations for `cmCTest`, `cmExecutionStatus`, and `cmListFileArgument`.
- STL vector/string support.

## Integration Points
- Base for all CTest script commands, including handler-oriented subclasses.
- Carries the owning `cmCTest` pointer into derived commands so they can access global test/dashboard state.

## Risks
- Raw `cmCTest*` ownership is non-owning and assumed valid for the command lifetime.
- Because the class is copyable, accidental copying of command objects still shares the same raw `CTest` pointer.

## Test/Build Signals
Confidence comes from every derived command continuing to compile against the `InitialPass()` signature and from integration tests showing proper argument expansion and dispatch through the call operator.
