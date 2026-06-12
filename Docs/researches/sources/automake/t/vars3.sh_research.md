# Research: sources/automake/t/vars3.sh

## Purpose
Exercises the portability warning machinery for non-POSIX variable and function syntax while proving that valid make automatic variables are left alone.

## Important APIs/Data Structures
Prominent macros/variables: `AUTOMAKE_OPTIONS`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test.

## Dependencies
Depends on Automake’s shell-test harness via `test-init.sh`. The file mainly depends on Automake option parsing around `AUTOMAKE_OPTIONS`, `$ACLOCAL`, `$AUTOMAKE`.

## Integration Points
Automake variable parsing and diagnostics. Exposed integration symbols include `AUTOMAKE_OPTIONS`. It acts as a parser-policy regression test for Automake itself rather than as a reusable package script.

## Risks
The main risk is parser or diagnostic drift: false positives, missing errors, or rewritten variables that change generated `Makefile.in` semantics.

## Test/Build Signals
Content signal: validates generated files or diagnostics with targeted grep checks.
