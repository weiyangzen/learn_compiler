# Research: sources/automake/t/yacc-nodist.sh

## Purpose
Checks that parser sources placed in `nodist_` variables are buildable locally but absent from the distribution tarball.

## Important APIs/Data Structures
Harness/tool gate: `cc`, `yacc`. Prominent macros/variables: `AM_MAINTAINER_MODE`, `AC_PROG_CC`, `AC_PROG_YACC`, `AC_CONFIG_FILES`, `AC_OUTPUT`, `AM_LFLAGS`, `AM_YFLAGS`, `SUBDIRS`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test. Configures the temporary package, sometimes both in-tree and from a separate build directory, to cover VPATH behavior. Invokes `make` targets that exercise the generated rules, then asserts success or failure with file checks, greps, and timestamp comparisons.

## Dependencies
Declared tool prerequisites: `cc`, `yacc`. Depends on Automake’s shell-test harness via `test-init.sh`. Key build-time inputs are `AC_PROG_YACC`, `BUILT_SOURCES`, `AM_YFLAGS`, `YFLAGS`.

## Integration Points
Automake Yacc integration. Exposed integration symbols include `AM_MAINTAINER_MODE`, `AC_PROG_CC`, `AC_PROG_YACC`, `AC_CONFIG_FILES`, `AC_OUTPUT`, `AM_LFLAGS`. It integrates with Automake’s Yacc backend, especially generated source/header naming, `ylwrap`, and how `Makefile.in` encodes parser rebuild dependencies.

## Risks
The fragile points are output naming, `ylwrap` mediation, timestamp-based rebuild logic, distribution completeness, VPATH behavior, and the split between `distclean` and `maintainer-clean`. A failure here often means generated artifacts are missing from `DIST_COMMON` or the tarball cannot rebuild from its distributed state.

## Test/Build Signals
Distribution signal: runs `distcheck` or helper `yl_distcheck` to verify shipped generated files and rebuild behavior. Artifact signal: uses direct file-existence assertions on generated outputs.
