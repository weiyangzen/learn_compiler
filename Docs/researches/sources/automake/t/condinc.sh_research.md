# Research: sources/automake/t/condinc.sh

## Purpose
Make sure a conditional include statement is handled properly.

## Important APIs/Data Structures
- Autoconf/Automake entry points under test include `AM_CONDITIONAL`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `adjunct`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOMAKE` in the sequence required by the scenario.
- Control flow includes conditional branches for feature- or platform-sensitive expectations.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `automake`.
- Supporting shell utilities include `grep`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.

## Risks
- Conditional expansion is a risk area because Automake can accidentally leave behind stale rules, omit targets, or mis-handle guarded hooks.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.
- Dependency tracking is fragile when auxiliary directories, post-processing, or compiler-specific dep modes alter where `.Po` files should appear.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep '^target:' Makefile.in && exit 1`; `grep '^@TOBE_TRUE@target:' Makefile.in`.
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
