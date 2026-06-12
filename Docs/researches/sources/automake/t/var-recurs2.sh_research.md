# Research: sources/automake/t/var-recurs2.sh

## Purpose
Regression test that a substitution reference using `$(man_MANS:.1=.x)` is not mistaken for an illegal recursive variable definition.

## Important APIs/Data Structures
Prominent macros/variables: `EXTRA_DIST`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test.

## Dependencies
Depends on Automake’s shell-test harness via `test-init.sh`. The file mainly depends on Automake option parsing around `$ACLOCAL`, `$AUTOMAKE`.

## Integration Points
Automake variable parsing and diagnostics. Exposed integration symbols include `EXTRA_DIST`. It acts as a parser-policy regression test for Automake itself rather than as a reusable package script.

## Risks
The main risk is parser or diagnostic drift: false positives, missing errors, or rewritten variables that change generated `Makefile.in` semantics.

## Test/Build Signals
The file contains little embedded self-check logic; validation mainly comes from the higher-level build or release path that consumes it.
