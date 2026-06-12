# Research: sources/automake/t/remake-deleted-m4-file.sh

## Purpose
Test remake rules when an m4 file gets removed and the macros it defined get inlined into the caller. Try with both an indirect call and a direct one. This can be seen as testing the "deleted header file" issue w.r.t. aclocal.m4 dependencies. See also related test 'aclocal-deleted-header.sh'.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, using_gmake.
- Autoconf/Automake macros referenced in fixtures: AC_OUTPUT, AC_SUBST, AC_DEFUN.
- Generated fixture files or directories observed in the script: Makefile.am, m4/foo.m4, m4/bar.m4, m4.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as Makefile.am, m4/foo.m4, m4/bar.m4, m4.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, grep/diff/test assertions.
- Validates outcomes with assertions including: test:; test '$(the_answer)' -eq 42.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- External commands exercised directly: $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts

## Risks
- The script is timestamp-sensitive; it relies on explicit sleeps or ordered rebuilds to avoid false positives or false negatives.
- Behavior differs between GNU make and non-GNU make, so the test contains split code paths or intentionally weaker assertions.
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Uses `./configure` and `make` as the main execution boundary.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
