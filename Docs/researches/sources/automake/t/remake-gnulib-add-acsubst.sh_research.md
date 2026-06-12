# Research: sources/automake/t/remake-gnulib-add-acsubst.sh

## Purpose
Test remake rules when a new AC_SUBST'd variable is added, and C header files are involved. This test overlaps with others, and is not strictly necessary per se, but it exercises a real use case (from gnulib, see: <https://lists.gnu.org/archive/html/bug-gnulib/2011-04/msg00005.html> for more info).

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, using_gmake.
- Autoconf/Automake macros referenced in fixtures: AC_SUBST, AC_PROG_CC, AC_OUTPUT, AC_DEFUN.
- Generated fixture files or directories observed in the script: Makefile.am, m4/foo.m4, m4/bar.m4, foo.in.h, foo.c, m4.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as Makefile.am, m4/foo.m4, m4/bar.m4, foo.in.h, foo.c, m4.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, distcheck/distdir, grep/diff/test assertions.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- Runtime or tool prerequisites declared or implied: cc.
- External commands exercised directly: $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, distcheck/distdir, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- distribution checks via distdir/distcheck

## Risks
- The script is timestamp-sensitive; it relies on explicit sleeps or ordered rebuilds to avoid false positives or false negatives.
- Behavior differs between GNU make and non-GNU make, so the test contains split code paths or intentionally weaker assertions.
- The scenario depends on external tools or interpreters being available and behaving consistently across platforms.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Uses `./configure` and `make` as the main execution boundary.
- Includes packaging or distribution validation through `distcheck` or `distdir`.
