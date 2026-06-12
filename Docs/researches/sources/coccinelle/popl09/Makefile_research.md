# Research: sources/coccinelle/popl09/Makefile

## Purpose
Registers `popl09` as a library build target by delegating to the shared library Makefile.

## Important APIs/Data Structures
Defines `LIBRARY=popl09` and includes `../Makefile.library`.

## Control Flow
All actual build flow lives in the included shared make rules. This file only selects the library name and inherits the generic behavior.

## Dependencies
Depends entirely on `../Makefile.library`.

## Integration Points
It is the build-system anchor that makes the `popl09` directory participate in the project’s standard library compilation path.

## Risks
Because nearly everything is delegated, behavior changes in the shared make fragment affect this library implicitly.

## Test/Build Signals
The relevant signal is whether the shared library build successfully produces the `popl09` artifacts.
