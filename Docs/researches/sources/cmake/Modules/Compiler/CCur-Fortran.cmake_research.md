# Research: sources/cmake/Modules/Compiler/CCur-Fortran.cmake

## Purpose
Acts as a thin alias layer that reuses another compiler-family module rather than defining new behavior locally.

## Important APIs/Data Structures
The file exposes no local functions. Its only substantive API is inclusion of Compiler/GNU-Fortran, sometimes accompanied by one or two language-specific variable assignments.

## Control Flow
Control flow is minimal: include the referenced base compiler module and optionally publish a very small amount of language-specific metadata such as source extensions or warning options.

## Dependencies
It depends entirely on the included base compiler module to do the real toolchain setup.

## Integration Points
These alias files allow CMake’s compiler-selection logic to map multiple compiler IDs or languages onto a shared implementation without duplicating the whole variable table.

## Risks
The main risk is hidden coupling: if the included base module changes assumptions, this alias inherits them silently.

## Test/Build Signals
The signal is simply that the expected base-module variables are available after inclusion.
