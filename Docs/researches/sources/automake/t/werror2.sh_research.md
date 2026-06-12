# Research: sources/automake/t/werror2.sh

## Purpose
Regression test that a failed `Makefile.in` regeneration leaves the previous generated file intact rather than half-overwriting it.

## Important APIs/Data Structures
Prominent macros/variables: `AC_OUTPUT`, `AUTOMAKE_OPTIONS`, `foo_SOURCES`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test. Configures the temporary package, sometimes both in-tree and from a separate build directory, to cover VPATH behavior. Invokes `make` targets that exercise the generated rules, then asserts success or failure with file checks, greps, and timestamp comparisons.

## Dependencies
Depends on Automake’s shell-test harness via `test-init.sh`. The file mainly depends on Automake option parsing around `AUTOMAKE_OPTIONS`, `$ACLOCAL`, `$AUTOMAKE`.

## Integration Points
Automake warning policy resolution. Exposed integration symbols include `AC_OUTPUT`, `AUTOMAKE_OPTIONS`, `foo_SOURCES`. It acts as a parser-policy regression test for Automake itself rather than as a reusable package script.

## Risks
These tests pin down precedence between CLI options, `AM_INIT_AUTOMAKE`, `AUTOMAKE_OPTIONS`, and strictness presets, so regressions usually alter diagnostics rather than build artifacts.

## Test/Build Signals
The file contains little embedded self-check logic; validation mainly comes from the higher-level build or release path that consumes it.
