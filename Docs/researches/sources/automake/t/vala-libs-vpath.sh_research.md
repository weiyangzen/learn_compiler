# Research: sources/automake/t/vala-libs-vpath.sh

## Purpose
Exercises an out-of-tree VPATH build for a libtool-backed Vala library that also consumes a hand-written `.vapi` interface and C helper source.

## Important APIs/Data Structures
Harness/tool gate: `valac`, `cc`, `pkg-config`, `libtoolize`, `GNUmake`. Prominent macros/variables: `AC_INIT`, `AC_CONFIG_MACRO_DIR`, `AM_INIT_AUTOMAKE`, `AM_PROG_AR`, `LT_INIT`, `AC_PROG_CC`, `AM_PROG_VALAC`, `PKG_CHECK_MODULES`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test. Configures the temporary package, sometimes both in-tree and from a separate build directory, to cover VPATH behavior. Invokes `make` targets that exercise the generated rules, then asserts success or failure with file checks, greps, and timestamp comparisons.

## Dependencies
Declared tool prerequisites: `valac`, `cc`, `pkg-config`, `libtoolize`, `GNUmake`. Depends on Automake’s shell-test harness via `test-init.sh`. Autoconf/Automake macro dependencies include `AM_PROG_VALAC`, `PKG_CHECK_MODULES`, `LT_INIT`, `AC_PROG_CC`.

## Integration Points
Automake Vala support. Exposed integration symbols include `AC_INIT`, `AC_CONFIG_MACRO_DIR`, `AM_INIT_AUTOMAKE`, `AM_PROG_AR`, `LT_INIT`, `AC_PROG_CC`. Its assertions pin down how Automake synthesizes Vala-generated C, stamp files, optional headers, and distribution/cleanup rules for downstream packages.

## Risks
Regressions here usually show up as stale `.stamp` files, missing generated C/header outputs, broken VPATH handling, or incorrect cleanup semantics.

## Test/Build Signals
VPATH signal: executes at least one out-of-tree configure/build sequence. Artifact signal: uses direct file-existence assertions on generated outputs.
