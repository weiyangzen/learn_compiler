# Research: sources/automake/t/dash.sh

## Purpose
Test to make sure '-' can be used in path. Report from Matthew D. Langston.

## Important APIs/Data Structures
- Temporary fixtures and outputs include `Makefile.am`, `Make-lang`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOMAKE` in the sequence required by the scenario.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `automake`.

## Integration Points
- The main integration point is the generated `Makefile.in`/`configure` pair and the observable build-system behavior derived from them.

## Risks
- The scenario is guarding against cases where generated build files look plausible but encode the wrong dependency edges or target behavior once executed.

## Test/Build Signals
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
