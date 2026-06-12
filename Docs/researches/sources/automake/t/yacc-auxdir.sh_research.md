# Research: sources/automake/t/yacc-auxdir.sh

## Purpose
Verifies `ylwrap` is installed and referenced from the configured auxiliary directory rather than each source directory.

## Important APIs/Data Structures
Prominent macros/variables: `AC_INIT`, `AC_CONFIG_AUX_DIR`, `AM_INIT_AUTOMAKE`, `AC_CONFIG_FILES`, `AC_PROG_CC`, `AC_PROG_YACC`, `AM_YFLAGS`, `AM_LFLAGS`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test.

## Dependencies
Depends on Automake’s shell-test harness via `test-init.sh`. Key build-time inputs are `AC_PROG_YACC`, `ylwrap`, `AM_YFLAGS`, `YFLAGS`.

## Integration Points
Automake Yacc integration. Exposed integration symbols include `AC_INIT`, `AC_CONFIG_AUX_DIR`, `AM_INIT_AUTOMAKE`, `AC_CONFIG_FILES`, `AC_PROG_CC`, `AC_PROG_YACC`. It integrates with Automake’s Yacc backend, especially generated source/header naming, `ylwrap`, and how `Makefile.in` encodes parser rebuild dependencies.

## Risks
The fragile points are output naming, `ylwrap` mediation, timestamp-based rebuild logic, distribution completeness, VPATH behavior, and the split between `distclean` and `maintainer-clean`.

## Test/Build Signals
Content signal: validates generated files or diagnostics with targeted grep checks. Artifact signal: uses direct file-existence assertions on generated outputs.
