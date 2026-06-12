# Research: sources/automake/t/confincl.sh

## Purpose
This tests for a bug reported by Gord Matzigkeit. If config.h is not used, @CONFIG_INCLUDE_SPEC@ should not appear in Makefile.in.

## Important APIs/Data Structures
- Autoconf/Automake entry points under test include `AC_PROG_CC`.
- Generated `Makefile.am` data is organized around variables such as `bin_PROGRAMS`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOMAKE` in the sequence required by the scenario.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `automake`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- Generated configuration headers feed into later compilation or installation steps, making configure-time output part of the integration contract.

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `$FGREP '@CONFIG_INCLUDE_SPEC@' Makefile.in && exit 1`.
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
