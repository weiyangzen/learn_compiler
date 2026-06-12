# Research: sources/coccinelle/python/Makefile

## Purpose
Registers the Python support directory as a library-style subbuild by delegating to the shared make infrastructure.

## Important APIs/Data Structures
Defines `LIBRARY=python` and includes `../Makefile.library`.

## Control Flow
All actual build behavior comes from the included make fragment. This file only chooses the library identity.

## Dependencies
Depends on `../Makefile.library`.

## Integration Points
Makes the Python support subtree participate in the top-level Coccinelle build.

## Risks
Behavior is implicit in the shared rules, so local readers need outside context to understand exact build steps.

## Test/Build Signals
Build success is determined by whether the shared rules can compile and package the Python support code.
