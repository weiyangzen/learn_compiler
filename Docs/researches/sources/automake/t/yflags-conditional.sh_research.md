# Research: sources/automake/t/yflags-conditional.sh

## Purpose
Negative parser-analysis test for conditionally defined `YFLAGS`, `AM_YFLAGS`, and `*_YFLAGS`, plus a false-positive guard.

## Important APIs/Data Structures
Prominent macros/variables: `AC_PROG_CC`, `AC_SUBST`, `AC_PROG_YACC`, `AM_SUBST_NOTMAKE`, `AM_CONDITIONAL`, `AM_YFLAGS`, `YFLAGS`, `bin_PROGRAMS`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test. For negative cases, expects Automake itself to fail and then verifies the exact diagnostic class and line mapping.

## Dependencies
Depends on Automake’s shell-test harness via `test-init.sh`. Key build-time inputs are `AC_PROG_YACC`, `ylwrap`, `AM_YFLAGS`, `YFLAGS`.

## Integration Points
Automake Yacc integration. Exposed integration symbols include `AC_PROG_CC`, `AC_SUBST`, `AC_PROG_YACC`, `AM_SUBST_NOTMAKE`, `AM_CONDITIONAL`, `AM_YFLAGS`. It integrates with Automake’s Yacc backend, especially generated source/header naming, `ylwrap`, and how `Makefile.in` encodes parser rebuild dependencies.

## Risks
The fragile points are output naming, `ylwrap` mediation, timestamp-based rebuild logic, distribution completeness, VPATH behavior, and the split between `distclean` and `maintainer-clean`. Because the expected outcome is a specific failure, even helpful wording changes or shifted line numbers can invalidate the test.

## Test/Build Signals
Negative-path signal: expects Automake to fail and then greps stderr for the exact class of diagnostic. Content signal: validates generated files or diagnostics with targeted grep checks.
