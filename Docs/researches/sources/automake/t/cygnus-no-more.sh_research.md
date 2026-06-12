# Research: sources/automake/t/cygnus-no-more.sh

## Purpose
Check that support for Cygnus-style trees is deprecated. That feature will be removed in the next major Automake release. See automake bug#11034.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `warn_rx`, `AUTOMAKE`.
- Temporary fixtures and outputs include `Makefile.am`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL` in the sequence required by the scenario.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`.
- Supporting shell utilities include `grep`, `sed`, `diff`, `rm`, `mv`.

## Integration Points
- The main integration point is the generated `Makefile.in`/`configure` pair and the observable build-system behavior derived from them.

## Risks
- Conditional expansion is a risk area because Automake can accidentally leave behind stale rules, omit targets, or mis-handle guarded hooks.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep "^Makefile\.am:1:.*$warn_rx" stderr`; `diff configure.ac t && fatal_ "failed to edit configure.ac"`; `grep "^configure\.ac:2:.*$warn_rx" stderr`.
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
