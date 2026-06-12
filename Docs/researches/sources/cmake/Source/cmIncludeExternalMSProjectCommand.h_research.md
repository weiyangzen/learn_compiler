# Research: sources/cmake/Source/cmIncludeExternalMSProjectCommand.h

## Purpose
Declares the command handler for `include_external_msproject()`.

## Important APIs/Data Structures
- `bool cmIncludeExternalMSProjectCommand(std::vector<std::string> const& args, cmExecutionStatus& status);`

## Control Flow
The header exposes a single command entry point used by the listfile command dispatcher. All Windows-specific target synthesis lives in the implementation.

## Dependencies
Interface-level dependencies are limited to standard strings/vectors and the forward declaration of `cmExecutionStatus`.

## Integration Points
Command registration includes this header to bind the `include_external_msproject` keyword to its implementation.

## Risks
The declaration is stable, but platform-specific behavior means consumers cannot infer from the interface that non-Windows builds are mostly inert.

## Test/Build Signals
Only compile-time linkage is visible here. Functional confidence must come from Windows generator tests.
