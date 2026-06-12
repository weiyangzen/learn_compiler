# Research: sources/automake/t/remake-gnulib-remove-header.sh

## Purpose
Test remake rules when a C header "guarded" by AC_SUBST'd variables is not needed anymore, or when it's needed again. This test requires some user-level machinery, overlaps with other tests, and is not strictly necessary per se, but it exercises a real, important use case (from gnulib, see: <https://lists.gnu.org/archive/html/bug-gnulib/2011-04/msg00005.html> for more info).

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, skip_, fatal_, using_gmake.
- Autoconf/Automake macros referenced in fixtures: AC_SUBST, AC_CONFIG_HEADERS, AC_PROG_CC, AC_OUTPUT, AC_DEFUN, AC_DEFINE_UNQUOTED, AM_CONDITIONAL.
- Generated fixture files or directories observed in the script: Makefile.am, macros.m4, stdio.in.h, foo.c, build.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as Makefile.am, macros.m4, stdio.in.h, foo.c, build.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, $AUTOHEADER, $MAKE, grep/diff/test assertions.
- Validates outcomes with assertions including: test -f stdio.h; diff $srcdir/macros.m4 t && fatal_ "failed to edit macros.m4"; test ! -e stdio.h.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- Runtime or tool prerequisites declared or implied: cc.
- External commands exercised directly: $ACLOCAL, $AUTOCONF, $AUTOMAKE, $AUTOHEADER, $MAKE, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts

## Risks
- The script is timestamp-sensitive; it relies on explicit sleeps or ordered rebuilds to avoid false positives or false negatives.
- Behavior differs between GNU make and non-GNU make, so the test contains split code paths or intentionally weaker assertions.
- The scenario depends on external tools or interpreters being available and behaving consistently across platforms.
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Uses `./configure` and `make` as the main execution boundary.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
