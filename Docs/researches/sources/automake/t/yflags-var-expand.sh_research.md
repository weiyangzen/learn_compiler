# Research: sources/automake/t/yflags-var-expand.sh

## Purpose
Regression that Automake expands variable references before deciding whether `-d` is present in Yacc flags.

## Important APIs/Data Structures
Prominent macros/variables: `AM_YFLAGS`, `AC_PROG_CC`, `AC_PROG_YACC`, `AM_LFLAGS`, `YFLAGS`, `AUTOMAKE_OPTIONS`, `bin_PROGRAMS`, `foo_SOURCES`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test.

## Dependencies
Depends on Automake’s shell-test harness via `test-init.sh`. Key build-time inputs are `AC_PROG_YACC`, `AM_YFLAGS`, `YFLAGS`.

## Integration Points
Automake Yacc integration. Exposed integration symbols include `AM_YFLAGS`, `AC_PROG_CC`, `AC_PROG_YACC`, `AM_LFLAGS`, `YFLAGS`, `AUTOMAKE_OPTIONS`. It integrates with Automake’s Yacc backend, especially generated source/header naming, `ylwrap`, and how `Makefile.in` encodes parser rebuild dependencies.

## Risks
The fragile points are output naming, `ylwrap` mediation, timestamp-based rebuild logic, distribution completeness, VPATH behavior, and the split between `distclean` and `maintainer-clean`.

## Test/Build Signals
Content signal: validates generated files or diagnostics with targeted grep checks.
