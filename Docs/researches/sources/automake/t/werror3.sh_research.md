# Research: sources/automake/t/werror3.sh

## Purpose
Checks that a local `-Werror` setting in one subdirectory does not leak into another `Makefile.am`, even with threaded Automake execution.

## Important APIs/Data Structures
Prominent macros/variables: `AC_CONFIG_FILES`, `AC_OUTPUT`, `AUTOMAKE_OPTIONS`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test.

## Dependencies
Depends on Automake’s shell-test harness via `test-init.sh`. The file mainly depends on Automake option parsing around `AUTOMAKE_OPTIONS`, `$ACLOCAL`.

## Integration Points
Automake warning policy resolution. Exposed integration symbols include `AC_CONFIG_FILES`, `AC_OUTPUT`, `AUTOMAKE_OPTIONS`. It acts as a parser-policy regression test for Automake itself rather than as a reusable package script.

## Risks
These tests pin down precedence between CLI options, `AM_INIT_AUTOMAKE`, `AUTOMAKE_OPTIONS`, and strictness presets, so regressions usually alter diagnostics rather than build artifacts.

## Test/Build Signals
Content signal: validates generated files or diagnostics with targeted grep checks.
