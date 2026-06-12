# Research: sources/automake/t/cond42.sh

## Purpose
Exercises an Automake shell test scenario by generating a minimal package, running the relevant Autotools commands, and checking the expected outcome.

## Important APIs/Data Structures
- Autoconf/Automake entry points under test include `AM_CONDITIONAL`, `AM_COND_IF`, `AC_OUTPUT`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL` in the sequence required by the scenario.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`.
- Supporting shell utilities include `grep`, `sed`, `rm`, `mv`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.

## Risks
- Conditional expansion is a risk area because Automake can accidentally leave behind stale rules, omit targets, or mis-handle guarded hooks.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep '^configure\.ac:8:.* condition stack' stderr`; `grep '^configure\.ac:7:.* else without if' stderr`; `grep '^configure\.ac:7:.* endif without if' stderr`; `grep '^configure\.ac:7:.* not enough arguments.* _AM_COND_IF' stderr`; `grep '^configure\.ac:8:.* not enough arguments.* _AM_COND_ENDIF' stderr`, ....
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
