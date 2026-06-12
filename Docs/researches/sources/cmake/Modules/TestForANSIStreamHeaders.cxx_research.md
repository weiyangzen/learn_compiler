# Research: sources/cmake/Modules/TestForANSIStreamHeaders.cxx

## Purpose
Minimal probe program for testing availability of standard stream headers without `.h`.

## Important APIs/Data Structures
- `#include <iostream>`
- `int main(int, char*[]) { return 0; }`

## Control Flow
- Compile-only probe with a trivial successful `main`.

## Dependencies
- Requires the compiler and standard library to resolve `<iostream>`.

## Integration Points
- Used as a representative source by stream-header detection workflows and documentation for the related CMake module.

## Risks
- It only proves header presence and syntactic acceptability, not broader iostream behavior.

## Test/Build Signals
- Successful compilation is the only signal; runtime is irrelevant.
