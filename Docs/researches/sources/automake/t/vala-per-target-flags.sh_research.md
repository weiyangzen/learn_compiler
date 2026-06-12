# Research: sources/automake/t/vala-per-target-flags.sh

## Purpose
Verifies that per-target `*_VALAFLAGS` are honored so one Vala program sees a preprocessor define that another target does not.

## Important APIs/Data Structures
Harness/tool gate: `pkg-config`, `valac`, `gcc`, `GNUmake`. Prominent macros/variables: `AC_PROG_CC`, `AM_PROG_VALAC`, `PKG_CHECK_MODULES`, `AC_CONFIG_FILES`, `AC_OUTPUT`, `SUBDIRS`, `bin_PROGRAMS`, `foo_CFLAGS`.

## Control Flow
Sources `test-init.sh` to get the common Automake test harness, helper commands, and failure/reporting behavior. Synthesizes minimal `configure.ac`/`Makefile.am` inputs that isolate the specific regression being tested. Runs the relevant Autotools bootstrap steps so the generated `Makefile.in` or build rules reflect the scenario under test. Configures the temporary package, sometimes both in-tree and from a separate build directory, to cover VPATH behavior. Invokes `make` targets that exercise the generated rules, then asserts success or failure with file checks, greps, and timestamp comparisons.

## Dependencies
Declared tool prerequisites: `pkg-config`, `valac`, `gcc`, `GNUmake`. Depends on Automake’s shell-test harness via `test-init.sh`. Autoconf/Automake macro dependencies include `AM_PROG_VALAC`, `PKG_CHECK_MODULES`, `AC_PROG_CC`.

## Integration Points
Automake Vala support. Exposed integration symbols include `AC_PROG_CC`, `AM_PROG_VALAC`, `PKG_CHECK_MODULES`, `AC_CONFIG_FILES`, `AC_OUTPUT`, `SUBDIRS`. Its assertions pin down how Automake synthesizes Vala-generated C, stamp files, optional headers, and distribution/cleanup rules for downstream packages.

## Risks
Regressions here usually show up as stale `.stamp` files, missing generated C/header outputs, broken VPATH handling, or incorrect cleanup semantics. The file is sensitive to the GNU clean-level contract, so changing which generated files survive `distclean` versus `maintainer-clean` can break expectations. Runtime assertions are intentionally gated for cross builds, so accidental removal of that guard would make the test non-portable.

## Test/Build Signals
Cleanup signal: explicitly checks `maintainer-clean` for generated file removal. Clean-level signal: distinguishes `distclean` behavior from maintainer-only cleanup. Runtime signal: runs produced binaries only when the harness says the build is not cross-compiled. Artifact signal: uses direct file-existence assertions on generated outputs.
