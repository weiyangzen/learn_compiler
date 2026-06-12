# Research: sources/automake/t/yacc-cxx-grepping.sh

## Purpose
Greps generated make rules to verify C++ Yacc suffix mapping, output naming, and header generation decisions.

## Important APIs/Data Structures
Prominent macros/variables: `AC_PROG_CXX`, `AC_PROG_YACC`, `AM_LFLAGS`, `AM_YFLAGS`, `bin_PROGRAMS`, `foo_SOURCES`, `bar_SOURCES`, `baz_SOURCES`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test.

## Dependencies
Depends on Automake’s shell-test harness via `test-init.sh`. Key build-time inputs are `AC_PROG_YACC`, `AM_YFLAGS`, `YFLAGS`.

## Integration Points
Automake Yacc integration. Exposed integration symbols include `AC_PROG_CXX`, `AC_PROG_YACC`, `AM_LFLAGS`, `AM_YFLAGS`, `bin_PROGRAMS`, `foo_SOURCES`. It integrates with Automake’s Yacc backend, especially generated source/header naming, `ylwrap`, and how `Makefile.in` encodes parser rebuild dependencies.

## Risks
The fragile points are output naming, `ylwrap` mediation, timestamp-based rebuild logic, distribution completeness, VPATH behavior, and the split between `distclean` and `maintainer-clean`.

## Test/Build Signals
Content signal: validates generated files or diagnostics with targeted grep checks.
