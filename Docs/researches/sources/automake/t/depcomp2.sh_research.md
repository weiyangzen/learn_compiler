# Research: sources/automake/t/depcomp2.sh

## Purpose
Test to make sure that depcomp is not used when it's not installed From Pavel Roskin.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `required`.
- Autoconf/Automake entry points under test include `AC_CONFIG_FILES`, `AC_PROG_CC`, `AC_OUTPUT`.
- Generated `Makefile.am` data is organized around variables such as `SUBDIRS`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `subdir/Makefile.in`, `subdir/foo.c`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Declared prerequisites include `cc`.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script.
- Supporting shell utilities include `sed`, `mkdir`, `rm`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `test -s stderr2 && { cat stderr2; exit 1; }`.
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
