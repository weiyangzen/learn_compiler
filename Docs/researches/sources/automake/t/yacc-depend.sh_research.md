# Research: sources/automake/t/yacc-depend.sh

## Purpose
Dependency-tracking regression that merely touching a grammar should not rewrite the generated header unless its token interface changes.

## Important APIs/Data Structures
Harness/tool gate: `cc`, `yacc`. Prominent macros/variables: `AC_PROG_CC`, `AC_PROG_YACC`, `AC_OUTPUT`, `AM_YFLAGS`, `AM_LFLAGS`, `BUILT_SOURCES`, `bin_PROGRAMS`, `foo_SOURCES`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test. Configures the temporary package, sometimes both in-tree and from a separate build directory, to cover VPATH behavior. Invokes `make` targets that exercise the generated rules, then asserts success or failure with file checks, greps, and timestamp comparisons.

## Dependencies
Declared tool prerequisites: `cc`, `yacc`. Depends on Automake’s shell-test harness via `test-init.sh`. Key build-time inputs are `AC_PROG_YACC`, `BUILT_SOURCES`, `AM_YFLAGS`, `YFLAGS`.

## Integration Points
Automake Yacc integration. Exposed integration symbols include `AC_PROG_CC`, `AC_PROG_YACC`, `AC_OUTPUT`, `AM_YFLAGS`, `AM_LFLAGS`, `BUILT_SOURCES`. It integrates with Automake’s Yacc backend, especially generated source/header naming, `ylwrap`, and how `Makefile.in` encodes parser rebuild dependencies.

## Risks
The fragile points are output naming, `ylwrap` mediation, timestamp-based rebuild logic, distribution completeness, VPATH behavior, and the split between `distclean` and `maintainer-clean`.

## Test/Build Signals
The file contains little embedded self-check logic; validation mainly comes from the higher-level build or release path that consumes it.
