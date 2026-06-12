# Research: sources/cmake/Source/cmReturnCommand.h

## Purpose
Declares the `return()` command handler used by the CMake interpreter.

## Important APIs/data structures
Exports one free function, `cmReturnCommand`, with the standard command-handler signature.

## Control flow
The header itself contains no logic. Its role is to expose the command implementation to registration and dispatch code.

## Dependencies
Uses `std::string`, `std::vector`, and a forward declaration of `cmExecutionStatus`.

## Integration points
Pairs with `cmReturnCommand.cxx`, where policy-sensitive return semantics are implemented.

## Risks
Because the declaration is minimal, the key risk is not ABI complexity but semantic drift between command registration expectations and the implementation’s control-flow side effects.

## Test/build signals
No direct signals are present in the header beyond adherence to the common command entry-point convention.
