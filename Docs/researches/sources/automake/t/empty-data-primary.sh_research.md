# Research: sources/automake/t/empty-data-primary.sh

## Purpose
Test for bug where if the list of installables is empty, invalid sh code is generated.

## Important APIs/Data Structures
- The script mainly uses the `test-init.sh` harness and generated Autotools input files as its working state.

## Control Flow
- The script starts from the shared harness state and then mutates the temporary tree in place.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.

## Integration Points
- The main integration point is the generated `Makefile.in`/`configure` pair and the observable build-system behavior derived from them.

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
