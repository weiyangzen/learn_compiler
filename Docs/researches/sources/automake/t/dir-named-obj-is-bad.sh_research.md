# Research: sources/automake/t/dir-named-obj-is-bad.sh

## Purpose
Naming a subdirectory 'obj/' is a bad idea.  Automake should say so.

## Important APIs/Data Structures
- Autoconf/Automake entry points under test include `AC_CONFIG_FILES`, `AC_OUTPUT`, `AC_INIT`, `AC_CONFIG_AUX_DIR`, `AM_INIT_AUTOMAKE`.
- Generated `Makefile.am` data is organized around variables such as `SUBDIRS`, `FOO`, `DIST_SUBDIRS`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `obj/Makefile.am`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL` in the sequence required by the scenario.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`.
- Supporting shell utilities include `grep`, `mkdir`, `rm`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep "^Makefile\.am:1:.*'obj'.*BSD make" stderr`; `grep "^Makefile\\.am:2:.*'obj'.*BSD make" stderr`; `grep "^configure\.ac:2:.*'obj'.*BSD make" stderr`.
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
