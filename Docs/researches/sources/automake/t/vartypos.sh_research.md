# Research: sources/automake/t/vartypos.sh

## Purpose
Tests typo diagnostics for normal program and archive canonical names across `*_SOURCES`, `*_LDADD`, `*_LDFLAGS`, and dependency variables.

## Important APIs/Data Structures
Prominent macros/variables: `AC_PROG_RANLIB`, `AC_OUTPUT`, `foo_SOURCES`, `foo_LDADD`, `foo_LDFLAGS`, `foo_DEPENDENCIES`, `bin_PROGRAMS`, `lib_LIBRARIES`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test. For negative cases, expects Automake itself to fail and then verifies the exact diagnostic class and line mapping.

## Dependencies
Depends on Automake’s shell-test harness via `test-init.sh`. The file mainly depends on Automake option parsing around `$ACLOCAL`, `$AUTOMAKE`.

## Integration Points
Automake variable parsing and diagnostics. Exposed integration symbols include `AC_PROG_RANLIB`, `AC_OUTPUT`, `foo_SOURCES`, `foo_LDADD`, `foo_LDFLAGS`, `foo_DEPENDENCIES`. It acts as a parser-policy regression test for Automake itself rather than as a reusable package script.

## Risks
The main risk is parser or diagnostic drift: false positives, missing errors, or rewritten variables that change generated `Makefile.in` semantics. Because the expected outcome is a specific failure, even helpful wording changes or shifted line numbers can invalidate the test.

## Test/Build Signals
Negative-path signal: expects Automake to fail and then greps stderr for the exact class of diagnostic. Content signal: validates generated files or diagnostics with targeted grep checks.
