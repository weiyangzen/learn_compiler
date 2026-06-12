# Research: sources/automake/t/dejagnu.sh

## Purpose
Superficial test to check that dejagnu tests and automake-style tests can coexist.  See also related deeper test 'check12.sh'.

## Important APIs/Data Structures
- Generated `Makefile.am` data is organized around variables such as `AUTOMAKE_OPTIONS`, `TESTS`.
- Temporary fixtures and outputs include `Makefile.am`.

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
- DejaGnu support is part of the surface area here, so the script checks files that the test-driver layer later consumes.

## Risks
- DejaGnu helper generation is easy to regress because ordering, append/extend semantics, and user edits all feed the same output files.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `test x"$am_serial_tests" = x"yes" || : > test-driver`; `grep '^check-TESTS' Makefile.in`; `grep '^check-DEJAGNU' Makefile.in`.
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
