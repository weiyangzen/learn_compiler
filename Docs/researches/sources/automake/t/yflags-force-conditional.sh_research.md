# Research: sources/automake/t/yflags-force-conditional.sh

## Purpose
Checks the fallback path where Automake is forced to live with conditional `*_YFLAGS` content and still emits usable build commands.

## Important APIs/Data Structures
Prominent macros/variables: `AC_SUBST`, `AC_PROG_YACC`, `AM_CONDITIONAL`, `AC_OUTPUT`, `AM_LFLAGS`, `AM_YFLAGS`, `AUTOMAKE_OPTIONS`, `YFLAGS`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test. Configures the temporary package, sometimes both in-tree and from a separate build directory, to cover VPATH behavior. Invokes `make` targets that exercise the generated rules, then asserts success or failure with file checks, greps, and timestamp comparisons.

## Dependencies
Depends on Automake’s shell-test harness via `test-init.sh`. Key build-time inputs are `AC_PROG_YACC`, `AM_YFLAGS`, `YFLAGS`.

## Integration Points
Automake Yacc integration. Exposed integration symbols include `AC_SUBST`, `AC_PROG_YACC`, `AM_CONDITIONAL`, `AC_OUTPUT`, `AM_LFLAGS`, `AM_YFLAGS`. It integrates with Automake’s Yacc backend, especially generated source/header naming, `ylwrap`, and how `Makefile.in` encodes parser rebuild dependencies.

## Risks
The fragile points are output naming, `ylwrap` mediation, timestamp-based rebuild logic, distribution completeness, VPATH behavior, and the split between `distclean` and `maintainer-clean`.

## Test/Build Signals
Cleanup signal: explicitly checks `maintainer-clean` for generated file removal. Content signal: validates generated files or diagnostics with targeted grep checks.
