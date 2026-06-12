# Research: sources/automake/t/depend4.sh

## Purpose
Check that dependencies are included when there are many header files.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `headers`.
- Generated `Makefile.am` data is organized around variables such as `bin_PROGRAMS`, `fred_SOURCES`.
- Temporary fixtures and outputs include `Makefile.am`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOMAKE` in the sequence required by the scenario.
- Control flow includes shell loops to iterate over repeated checks.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `automake`.
- Supporting shell utilities include `grep`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.
- Dependency tracking is fragile when auxiliary directories, post-processing, or compiler-specific dep modes alter where `.Po` files should appear.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `test 1 -eq $(grep -c '^@AMDEP_TRUE@@am__include@' Makefile.in)`.
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
