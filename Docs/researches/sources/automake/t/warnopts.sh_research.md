# Research: sources/automake/t/warnopts.sh

## Purpose
Verifies warning control can be applied per `Makefile.am`, so sibling directories can suppress different categories independently.

## Important APIs/Data Structures
Prominent macros/variables: `AC_CONFIG_FILES`, `AC_OUTPUT`, `AM_CPPFLAGS`, `AC_INIT`, `AM_INIT_AUTOMAKE`, `AUTOMAKE_OPTIONS`, `SUBDIRS`, `foo_SOURCES`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test. For negative cases, expects Automake itself to fail and then verifies the exact diagnostic class and line mapping.

## Dependencies
Depends on Automake’s shell-test harness via `test-init.sh`. The file mainly depends on Automake option parsing around `AM_INIT_AUTOMAKE`, `AUTOMAKE_OPTIONS`, `$ACLOCAL`, `$AUTOMAKE`.

## Integration Points
Automake warning policy resolution. Exposed integration symbols include `AC_CONFIG_FILES`, `AC_OUTPUT`, `AM_CPPFLAGS`, `AC_INIT`, `AM_INIT_AUTOMAKE`, `AUTOMAKE_OPTIONS`. It acts as a parser-policy regression test for Automake itself rather than as a reusable package script.

## Risks
These tests pin down precedence between CLI options, `AM_INIT_AUTOMAKE`, `AUTOMAKE_OPTIONS`, and strictness presets, so regressions usually alter diagnostics rather than build artifacts. Because the expected outcome is a specific failure, even helpful wording changes or shifted line numbers can invalidate the test.

## Test/Build Signals
Negative-path signal: expects Automake to fail and then greps stderr for the exact class of diagnostic. Content signal: validates generated files or diagnostics with targeted grep checks.
