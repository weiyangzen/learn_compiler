# Research: sources/automake/t/yacc-bison-skeleton.sh

## Purpose
Checks that Bison invoked as Yacc can generate a custom `glr.c` skeleton parser and ship enough generated output for dist builds without Bison.

## Important APIs/Data Structures
Harness/tool gate: `cc`, `bison`. Prominent macros/variables: `AC_PROG_CC`, `AC_C_INLINE`, `AC_PROG_YACC`, `AC_OUTPUT`, `AM_YFLAGS`, `AM_LFLAGS`, `BUILT_SOURCES`, `bin_PROGRAMS`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test. Configures the temporary package, sometimes both in-tree and from a separate build directory, to cover VPATH behavior. Invokes `make` targets that exercise the generated rules, then asserts success or failure with file checks, greps, and timestamp comparisons.

## Dependencies
Declared tool prerequisites: `cc`, `bison`. Depends on Automake’s shell-test harness via `test-init.sh`. Key build-time inputs are `AC_PROG_YACC`, `BUILT_SOURCES`, `AM_YFLAGS`, `YFLAGS`.

## Integration Points
Automake Yacc integration. Exposed integration symbols include `AC_PROG_CC`, `AC_C_INLINE`, `AC_PROG_YACC`, `AC_OUTPUT`, `AM_YFLAGS`, `AM_LFLAGS`. It integrates with Automake’s Yacc backend, especially generated source/header naming, `ylwrap`, and how `Makefile.in` encodes parser rebuild dependencies.

## Risks
The fragile points are output naming, `ylwrap` mediation, timestamp-based rebuild logic, distribution completeness, VPATH behavior, and the split between `distclean` and `maintainer-clean`. A failure here often means generated artifacts are missing from `DIST_COMMON` or the tarball cannot rebuild from its distributed state.

## Test/Build Signals
Distribution signal: runs `distcheck` or helper `yl_distcheck` to verify shipped generated files and rebuild behavior. VPATH signal: executes at least one out-of-tree configure/build sequence.
