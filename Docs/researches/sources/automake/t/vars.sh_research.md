# Research: sources/automake/t/vars.sh

## Purpose
Checks that assignments containing literal `=` characters are preserved when Automake rewrites variables into `Makefile.in`.

## Important APIs/Data Structures
The file is intentionally small and declarative; its key “API” is the generated input it provides to surrounding Autotools or CI machinery.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test.

## Dependencies
Depends on Automake’s shell-test harness via `test-init.sh`. The file mainly depends on Automake option parsing around `$ACLOCAL`, `$AUTOMAKE`.

## Integration Points
Automake variable parsing and diagnostics. It acts as a parser-policy regression test for Automake itself rather than as a reusable package script.

## Risks
The main risk is parser or diagnostic drift: false positives, missing errors, or rewritten variables that change generated `Makefile.in` semantics.

## Test/Build Signals
Content signal: validates generated files or diagnostics with targeted grep checks.
