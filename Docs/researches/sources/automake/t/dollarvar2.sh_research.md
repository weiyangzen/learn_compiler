# Research: sources/automake/t/dollarvar2.sh

## Purpose
Test to make sure that -Wportability turns on portability-recursive, likewise for -Wno-...

## Important APIs/Data Structures
- Generated `Makefile.am` data is organized around variables such as `x`, `bla`, `oops`.
- Temporary fixtures and outputs include `Makefile.am`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOMAKE` in the sequence required by the scenario.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `automake`.
- Supporting shell utilities include `grep`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.

## Risks
- The scenario is guarding against cases where generated build files look plausible but encode the wrong dependency edges or target behavior once executed.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep 'recursive variable expansion' stderr`; `grep 'recursive variable expansion' stderr`; `grep 'recursive variable expansion' stderr`; `grep 'var-with-dash' stderr`; `grep 'recursive variable expansion' stderr && exit 1`, ....
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
