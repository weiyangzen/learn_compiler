# Research: sources/automake/t/yacc-line.sh

## Purpose
Verifies Automake adjusts `#line` directives correctly in both in-tree and VPATH builds, including `subdir-objects` cases.

## Important APIs/Data Structures
Harness/tool gate: `cc`, `yacc`. Prominent macros/variables: `AC_CONFIG_FILES`, `AC_PROG_CC`, `AC_PROG_YACC`, `AC_OUTPUT`, `AM_LFLAGS`, `AM_YFLAGS`, `SUBDIRS`, `AUTOMAKE_OPTIONS`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test. Invokes `make` targets that exercise the generated rules, then asserts success or failure with file checks, greps, and timestamp comparisons.

## Dependencies
Declared tool prerequisites: `cc`, `yacc`. Depends on Automake’s shell-test harness via `test-init.sh`. Key build-time inputs are `AC_PROG_YACC`, `AM_YFLAGS`, `YFLAGS`.

## Integration Points
Automake Yacc integration. Exposed integration symbols include `AC_CONFIG_FILES`, `AC_PROG_CC`, `AC_PROG_YACC`, `AC_OUTPUT`, `AM_LFLAGS`, `AM_YFLAGS`. It integrates with Automake’s Yacc backend, especially generated source/header naming, `ylwrap`, and how `Makefile.in` encodes parser rebuild dependencies.

## Risks
The fragile points are output naming, `ylwrap` mediation, timestamp-based rebuild logic, distribution completeness, VPATH behavior, and the split between `distclean` and `maintainer-clean`.

## Test/Build Signals
VPATH signal: executes at least one out-of-tree configure/build sequence. Content signal: validates generated files or diagnostics with targeted grep checks.
