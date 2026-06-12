# Research: sources/automake/t/dollarvar.sh

## Purpose
Test to make sure that -Wportability complains about recursive variable expansions and variables containing '$', '$(...)', or '${...}' in the name.  We support recursive variable expansions using the latter two constructs for the 'silent-rules' option, and they are rather widely supported in practice.  OTOH variable definitions containing a '$' on the left hand side of an assignment are not portable in practice, even though POSIX allows them.  :-/

## Important APIs/Data Structures
- Generated `Makefile.am` data is organized around variables such as `x`, `bla`, `bli`, `blo`.
- Temporary fixtures and outputs include `Makefile.am`.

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
- The scenario is guarding against cases where generated build files look plausible but encode the wrong dependency edges or target behavior once executed.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep 'Makefile.am:2' stderr`; `grep 'Makefile.am:3' stderr`; `grep 'Makefile.am:4' stderr`; `grep 'Makefile.am:5' stderr`; `grep 'Makefile.am:6' stderr`, ....
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
