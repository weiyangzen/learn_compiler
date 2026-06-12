# Research: sources/automake/t/vala-libs.sh

## Purpose
Covers in-tree generation of both a static archive and a libtool library from Vala sources, including generated companion `.c` files and a custom rule for a second Vala source.

## Important APIs/Data Structures
Harness/tool gate: `valac`, `cc`, `pkg-config`, `libtoolize`, `GNUmake`. Prominent macros/variables: `AC_PROG_CC`, `AM_PROG_AR`, `AC_PROG_RANLIB`, `AC_PROG_LIBTOOL`, `AM_PROG_VALAC`, `PKG_CHECK_MODULES`, `AC_OUTPUT`, `AM_CFLAGS`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test. Configures the temporary package, sometimes both in-tree and from a separate build directory, to cover VPATH behavior. Invokes `make` targets that exercise the generated rules, then asserts success or failure with file checks, greps, and timestamp comparisons.

## Dependencies
Declared tool prerequisites: `valac`, `cc`, `pkg-config`, `libtoolize`, `GNUmake`. Depends on Automake’s shell-test harness via `test-init.sh`. Autoconf/Automake macro dependencies include `AM_PROG_VALAC`, `PKG_CHECK_MODULES`, `AC_PROG_CC`.

## Integration Points
Automake Vala support. Exposed integration symbols include `AC_PROG_CC`, `AM_PROG_AR`, `AC_PROG_RANLIB`, `AC_PROG_LIBTOOL`, `AM_PROG_VALAC`, `PKG_CHECK_MODULES`. Its assertions pin down how Automake synthesizes Vala-generated C, stamp files, optional headers, and distribution/cleanup rules for downstream packages.

## Risks
Regressions here usually show up as stale `.stamp` files, missing generated C/header outputs, broken VPATH handling, or incorrect cleanup semantics. A failure here often means generated artifacts are missing from `DIST_COMMON` or the tarball cannot rebuild from its distributed state.

## Test/Build Signals
Distribution signal: runs `distcheck` or helper `yl_distcheck` to verify shipped generated files and rebuild behavior. Content signal: validates generated files or diagnostics with targeted grep checks. Artifact signal: uses direct file-existence assertions on generated outputs.
