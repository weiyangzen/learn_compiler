# Research: sources/automake/t/depend6.sh

## Purpose
Check for _AM_OUTPUT_DEPENDENCY_COMMANDS grouping bug, reported by Markus Duft.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `stat`.
- Autoconf/Automake entry points under test include `AC_PROG_CC`, `AC_OUTPUT`.
- Generated `Makefile.am` data is organized around variables such as `bin_PROGRAMS`, `foo_SOURCES`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `foo.c`, `foo.h`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script.
- Supporting shell utilities include `grep`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.
- Dependency tracking is fragile when auxiliary directories, post-processing, or compiler-specific dep modes alter where `.Po` files should appear.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep shift stderr && exit 1`.
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
