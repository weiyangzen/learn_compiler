# Research: sources/automake/t/vala-vapi.sh

## Purpose
Checks that `.vapi` and included header changes flow through Automake’s Vala dependency graph and trigger the right regeneration.

## Important APIs/Data Structures
Harness/tool gate: `pkg-config`, `valac`, `cc`, `GNUmake`. Prominent macros/variables: `AC_PROG_CC`, `AM_PROG_VALAC`, `PKG_CHECK_MODULES`, `AC_OUTPUT`, `AM_CFLAGS`, `bin_PROGRAMS`, `GOBJECT_CFLAGS`, `zardoz_SOURCES`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test. Configures the temporary package, sometimes both in-tree and from a separate build directory, to cover VPATH behavior. Invokes `make` targets that exercise the generated rules, then asserts success or failure with file checks, greps, and timestamp comparisons.

## Dependencies
Declared tool prerequisites: `pkg-config`, `valac`, `cc`, `GNUmake`. Depends on Automake’s shell-test harness via `test-init.sh`. Autoconf/Automake macro dependencies include `AM_PROG_VALAC`, `PKG_CHECK_MODULES`, `AC_PROG_CC`.

## Integration Points
Automake Vala support. Exposed integration symbols include `AC_PROG_CC`, `AM_PROG_VALAC`, `PKG_CHECK_MODULES`, `AC_OUTPUT`, `AM_CFLAGS`, `bin_PROGRAMS`. Its assertions pin down how Automake synthesizes Vala-generated C, stamp files, optional headers, and distribution/cleanup rules for downstream packages.

## Risks
Regressions here usually show up as stale `.stamp` files, missing generated C/header outputs, broken VPATH handling, or incorrect cleanup semantics. A failure here often means generated artifacts are missing from `DIST_COMMON` or the tarball cannot rebuild from its distributed state. Runtime assertions are intentionally gated for cross builds, so accidental removal of that guard would make the test non-portable.

## Test/Build Signals
Distribution signal: runs `distcheck` or helper `yl_distcheck` to verify shipped generated files and rebuild behavior. Runtime signal: runs produced binaries only when the harness says the build is not cross-compiled. Content signal: validates generated files or diagnostics with targeted grep checks.
