# Research: sources/automake/t/yacc-mix-c-cxx.sh

## Purpose
Stress test that C and C++ Yacc parsers with different suffixes can coexist in one directory across serial, parallel, and VPATH builds.

## Important APIs/Data Structures
Harness/tool gate: `cc`, `c++`, `yacc`. Prominent macros/variables: `AC_PROG_CC`, `AC_PROG_CXX`, `AC_PROG_YACC`, `AC_OUTPUT`, `AM_LFLAGS`, `AM_YFLAGS`, `BUILT_SOURCES`, `bin_PROGRAMS`. Named shell/Perl/Python entry points visible in this file include `edit()`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test. Invokes `make` targets that exercise the generated rules, then asserts success or failure with file checks, greps, and timestamp comparisons.

## Dependencies
Declared tool prerequisites: `cc`, `c++`, `yacc`. Depends on Automake’s shell-test harness via `test-init.sh`. Key build-time inputs are `AC_PROG_YACC`, `BUILT_SOURCES`, `AM_YFLAGS`, `YFLAGS`.

## Integration Points
Automake Yacc integration. Exposed integration symbols include `AC_PROG_CC`, `AC_PROG_CXX`, `AC_PROG_YACC`, `AC_OUTPUT`, `AM_LFLAGS`, `AM_YFLAGS`. It integrates with Automake’s Yacc backend, especially generated source/header naming, `ylwrap`, and how `Makefile.in` encodes parser rebuild dependencies.

## Risks
The fragile points are output naming, `ylwrap` mediation, timestamp-based rebuild logic, distribution completeness, VPATH behavior, and the split between `distclean` and `maintainer-clean`.

## Test/Build Signals
VPATH signal: executes at least one out-of-tree configure/build sequence. Artifact signal: uses direct file-existence assertions on generated outputs.
