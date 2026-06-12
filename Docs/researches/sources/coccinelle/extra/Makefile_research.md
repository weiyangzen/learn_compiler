# Research: sources/coccinelle/extra/Makefile

## Purpose
This Makefile declares the `extra` OCaml library subpackage within the Coccinelle build system.

## Important APIs/Data Structures
- `LIBRARY=extra`
- `include ../Makefile.library`

## Control Flow
There is no custom recipe logic. The build behavior is delegated entirely to the shared `Makefile.library` infrastructure after naming the library.

## Dependencies
It depends on the repository’s common OCaml build machinery in `../Makefile.library`.

## Integration Points
This file makes modules like `classic_patch.ml`, `kbuild.ml`, and `maintainers.ml` part of the buildable `extra` library collection.

## Risks
Because all logic is delegated, local build behavior is opaque unless `Makefile.library` is understood. Misnaming `LIBRARY` would break artifact naming or inclusion.

## Test/Build Signals
The presence of this file is itself a build signal that the `extra` modules are expected to compile as a library unit under the standard project machinery.
