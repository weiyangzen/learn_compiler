# Research: sources/automake/t/remake-include-aclocal.sh

## Purpose
Test remake rules for m4 files included (also recursively) by aclocal.m4. Keep in sync with sister tests: - remake-include-configure.sh - remake-include-makefile.sh

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, using_gmake.
- Autoconf/Automake macros referenced in fixtures: AC_CONFIG_MACRO_DIR, AC_SUBST, AC_OUTPUT, AC_DEFUN, AM_UNUSED.
- Generated fixture files or directories observed in the script: Makefile.am, m4, build.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as Makefile.am, m4, build.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, $MAKE, distcheck/distdir, grep/diff/test assertions.
- Validates outcomes with assertions including: test -f $(top_srcdir)/m4/foo.m4; test ! -r $(top_srcdir)/m4/bar.m4; test x'$(FINGERPRINT)' = x'DummyValue'.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- External commands exercised directly: $ACLOCAL, $AUTOCONF, $AUTOMAKE, $MAKE, distcheck/distdir, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- distribution checks via distdir/distcheck

## Risks
- The script is timestamp-sensitive; it relies on explicit sleeps or ordered rebuilds to avoid false positives or false negatives.
- Behavior differs between GNU make and non-GNU make, so the test contains split code paths or intentionally weaker assertions.
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Uses `./configure` and `make` as the main execution boundary.
- Includes packaging or distribution validation through `distcheck` or `distdir`.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
