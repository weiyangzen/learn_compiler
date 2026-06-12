# Research: sources/automake/t/depacl2.sh

## Purpose
Test to make sure dependencies work when required macro is part of autoconf.

## Important APIs/Data Structures
- The script mainly uses the `test-init.sh` harness and generated Autotools input files as its working state.

## Control Flow
- The script starts from the shared harness state and then mutates the temporary tree in place.
- It bootstraps the package with `$ACLOCAL` in the sequence required by the scenario.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`.

## Integration Points
- The main integration point is the generated `Makefile.in`/`configure` pair and the observable build-system behavior derived from them.

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.
- Dependency tracking is fragile when auxiliary directories, post-processing, or compiler-specific dep modes alter where `.Po` files should appear.

## Test/Build Signals
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
