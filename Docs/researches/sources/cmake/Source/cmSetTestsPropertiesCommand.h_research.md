# Research: sources/cmake/Source/cmSetTestsPropertiesCommand.h

## Purpose
Declares the `set_tests_properties()` command handler.

## Important APIs/data structures
Exports one free function, `cmSetTestsPropertiesCommand`.

## Control flow
The header only publishes the command signature used by the interpreter.

## Dependencies
Uses standard headers and a forward declaration of `cmExecutionStatus`.

## Integration points
Pairs with the implementation file that handles optional directory scoping and test property updates.

## Risks
The declaration is simple; the real compatibility burden lies in the implementation’s parser and error handling.

## Test/build signals
No direct signals beyond matching the normal command-entry pattern.
