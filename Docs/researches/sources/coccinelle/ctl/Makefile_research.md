# Research: sources/coccinelle/ctl/Makefile

## Purpose
Declares the `ctl` OCaml library sub-build by setting `LIBRARY=ctl` and delegating the actual rules to the shared library make infrastructure.

## Important APIs/Data Structures
The main build surface is the `LIBRARY` variable and the imported rules from `../Makefile.library`.

## Control Flow
The file is declarative. `make` loads the shared library rules and specializes them using the local `LIBRARY` setting.

## Dependencies
Depends directly on `../Makefile.library` and indirectly on the OCaml toolchain and repository-wide build variables that file expects.

## Integration Points
This is the subtree entry point that folds `ast_ctl`, `ctl_engine`, printers, wrappers, and tests into the common OCaml library build.

## Risks
Because the logic lives in the included makefile, failures can be indirect and harder to localize if local file names drift away from shared conventions.

## Test/Build Signals
A successful library build through this directory is the signal. Breakage usually shows up as missing OCaml targets or dependency-generation failures.
