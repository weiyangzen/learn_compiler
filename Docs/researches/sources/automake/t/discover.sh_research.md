# Research: sources/automake/t/discover.sh

## Purpose
Test to make sure LIBOBJS file cannot be mentioned explicitly.

## Important APIs/Data Structures
- Autoconf/Automake entry points under test include `AC_PROG_CC`, `AC_PROG_RANLIB`, `AM_PROG_AR`, `AC_LIBOBJ`, `AC_OUTPUT`.
- Generated `Makefile.am` data is organized around variables such as `noinst_LIBRARIES`, `libtu_a_SOURCES`, `libtu_a_LIBADD`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `fsusage.c`, `ar-lib`.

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

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep 'automatically discovered.*fsusage\.c.*explicitly mentioned' stderr`.
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
