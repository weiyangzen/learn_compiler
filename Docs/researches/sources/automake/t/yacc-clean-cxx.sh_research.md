# Research: sources/automake/t/yacc-clean-cxx.sh

## Purpose
Separates cleanup behavior for distributed versus `nodist_` generated C++ parser outputs and headers.

## Important APIs/Data Structures
Harness/tool gate: `c++`, `yacc`. Prominent macros/variables: `AC_PROG_CXX`, `AC_PROG_YACC`, `AC_CONFIG_FILES`, `AC_OUTPUT`, `AM_LFLAGS`, `AM_YFLAGS`, `YFLAGS`, `SUBDIRS`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test. Configures the temporary package, sometimes both in-tree and from a separate build directory, to cover VPATH behavior. Invokes `make` targets that exercise the generated rules, then asserts success or failure with file checks, greps, and timestamp comparisons.

## Dependencies
Declared tool prerequisites: `c++`, `yacc`. Depends on Automake’s shell-test harness via `test-init.sh`. Key build-time inputs are `AC_PROG_YACC`, `AM_YFLAGS`, `YFLAGS`.

## Integration Points
Automake Yacc integration. Exposed integration symbols include `AC_PROG_CXX`, `AC_PROG_YACC`, `AC_CONFIG_FILES`, `AC_OUTPUT`, `AM_LFLAGS`, `AM_YFLAGS`. It integrates with Automake’s Yacc backend, especially generated source/header naming, `ylwrap`, and how `Makefile.in` encodes parser rebuild dependencies.

## Risks
The fragile points are output naming, `ylwrap` mediation, timestamp-based rebuild logic, distribution completeness, VPATH behavior, and the split between `distclean` and `maintainer-clean`. The file is sensitive to the GNU clean-level contract, so changing which generated files survive `distclean` versus `maintainer-clean` can break expectations.

## Test/Build Signals
Cleanup signal: explicitly checks `maintainer-clean` for generated file removal. Artifact signal: uses direct file-existence assertions on generated outputs.
