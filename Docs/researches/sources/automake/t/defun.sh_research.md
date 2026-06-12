# Research: sources/automake/t/defun.sh

## Purpose
Make sure aclocal picks up on all macro definitions.

## Important APIs/Data Structures
- Autoconf/Automake entry points under test include `AC_DEFUN`, `AM_FUNC_THREE`, `AM_FUNC_TWO`, `AM_FUNC_ONE`, `AC_REQUIRE`.
- Temporary fixtures and outputs include `acinclude.m4`, `configure.ac`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF` in the sequence required by the scenario.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `autoconf`.
- Supporting shell utilities include `grep`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep '^@!GrepThisString!@$' configure`.
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
