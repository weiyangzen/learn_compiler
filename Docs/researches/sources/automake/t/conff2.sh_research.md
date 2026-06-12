# Research: sources/automake/t/conff2.sh

## Purpose
Make sure empty calls to AC_CONFIG_FILES or AC_CONFIG_HEADERS are diagnosed.

## Important APIs/Data Structures
- Autoconf/Automake entry points under test include `AC_INIT`, `AM_INIT_AUTOMAKE`, `AC_CONFIG_FILES`, `AC_CONFIG_HEADERS`, `AC_OUTPUT`.
- Temporary fixtures and outputs include `configure.ac`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL` in the sequence required by the scenario.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`.
- Supporting shell utilities include `grep`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- Generated configuration headers feed into later compilation or installation steps, making configure-time output part of the integration contract.

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep 'configure\.ac:3:.* arguments .*AC_CONFIG_FILES' stderr`; `grep 'configure\.ac:4:.* arguments .*AC_CONFIG_HEADERS' stderr`.
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
