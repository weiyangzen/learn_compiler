# Research: sources/automake/t/yflags-cxx.sh

## Purpose
C++ version of the precedence test that user `YFLAGS` overrides `AM_YFLAGS` and target-local flags.

## Important APIs/Data Structures
Prominent macros/variables: `AM_YFLAGS`, `AC_SUBST`, `AC_OUTPUT`, `AM_LFLAGS`, `YFLAGS`, `AUTOMAKE_OPTIONS`, `foo_YFLAGS`, `bin_PROGRAMS`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test. Configures the temporary package, sometimes both in-tree and from a separate build directory, to cover VPATH behavior. Invokes `make` targets that exercise the generated rules, then asserts success or failure with file checks, greps, and timestamp comparisons.

## Dependencies
Depends on Automake’s shell-test harness via `test-init.sh`. Key build-time inputs are `AM_YFLAGS`, `YFLAGS`.

## Integration Points
Automake Yacc integration. Exposed integration symbols include `AM_YFLAGS`, `AC_SUBST`, `AC_OUTPUT`, `AM_LFLAGS`, `YFLAGS`, `AUTOMAKE_OPTIONS`. It integrates with Automake’s Yacc backend, especially generated source/header naming, `ylwrap`, and how `Makefile.in` encodes parser rebuild dependencies.

## Risks
The fragile points are output naming, `ylwrap` mediation, timestamp-based rebuild logic, distribution completeness, VPATH behavior, and the split between `distclean` and `maintainer-clean`.

## Test/Build Signals
Content signal: validates generated files or diagnostics with targeted grep checks.
