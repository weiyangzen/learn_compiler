# Research: sources/automake/t/cxxcpp.sh

## Purpose
Make sure automake sees AC_PROG_CXXCPP.  From Garth Corral.

## Important APIs/Data Structures
- Autoconf/Automake entry points under test include `AC_PROG_CXXCPP`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`.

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
- Mixed-language compiler and linker selection is an integration point when the scenario depends on C++ support.

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep '^CXXCPP =' Makefile.in`.
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
