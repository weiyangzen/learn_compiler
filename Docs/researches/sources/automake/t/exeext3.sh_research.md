# Research: sources/automake/t/exeext3.sh

## Purpose
Make sure we can override a program rule.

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
- Supporting shell utilities include `grep`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `$FGREP 'maude$(EXEEXT):' Makefile.in`; `test 1 -eq $(grep -c 'maude.*:' Makefile.in)`; `$FGREP '3dldf$(EXEEXT):' Makefile.in`; `test 1 -eq $(grep -c '3dldf.*:' Makefile.in)`.
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
