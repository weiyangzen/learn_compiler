# Research: sources/cmake/Source/cmMessageCommand.h

## Purpose
Declares the built-in `message()` command entry point for the CMake interpreter.

## Important APIs/data structures
- Single function API: `cmMessageCommand(std::vector<std::string> const& args, cmExecutionStatus& status)`.
- The brief comment identifies its user-facing role: displaying messages to the user.

## Control flow
- The header keeps only the generic command signature, leaving message-type parsing, log-level handling, and diagnostics to the implementation.

## Dependencies
- Depends on `cmConfigure.h`, STL string/vector headers, and a forward declaration of `cmExecutionStatus`.

## Integration points
- Registered in the built-in command table and invoked whenever a CMake script evaluates `message(...)`.

## Risks
- The narrow declaration hides a wide range of behavior, including fatal errors and deprecation diagnostics, so reviewers need the implementation for semantics.

## Test/build signals
- Build signals are signature consistency and successful registration linkage.
- Runtime tests should cover the broad set of message submodes supported by the implementation.
