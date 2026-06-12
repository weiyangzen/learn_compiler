# Research: sources/coccinelle/globals/Makefile

## Purpose
This Makefile registers the `globals` OCaml library within the project build system.

## Important APIs/Data Structures
- `LIBRARY=globals`
- `include ../Makefile.library`

## Control Flow
Like the other sublibrary Makefiles in this subset, all build logic is delegated to shared infrastructure after naming the library.

## Dependencies
It depends on `../Makefile.library`.

## Integration Points
This file ensures modules such as `flag.ml`, `iteration.ml`, and regexp backends are compiled into the `globals` library.

## Risks
There is no local customization, so any issue must be resolved in the shared build machinery rather than here.

## Test/Build Signals
The file is a pure build declaration; successful project builds are its validation path.
