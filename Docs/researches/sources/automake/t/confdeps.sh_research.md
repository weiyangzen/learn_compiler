# Research: sources/automake/t/confdeps.sh

## Purpose
Make sure that config* files are properly regenerated.

## Important APIs/Data Structures
- The script mainly uses the `test-init.sh` harness and generated Autotools input files as its working state.

## Control Flow
- The script starts from the shared harness state and then mutates the temporary tree in place.
- It bootstraps the package with `$ACLOCAL`, `$AUTOMAKE` in the sequence required by the scenario.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `automake`.
- Supporting shell utilities include `grep`, `sed`, `mv`.

## Integration Points
- The main integration point is the generated `Makefile.in`/`configure` pair and the observable build-system behavior derived from them.

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep '^\$(ACLOCAL_M4):' Makefile.in`; `grep '^\$(ACLOCAL_M4):' Makefile.in && exit 1`.
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
