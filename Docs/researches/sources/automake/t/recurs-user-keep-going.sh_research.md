# Research: sources/automake/t/recurs-user-keep-going.sh

## Purpose
Check that user recursion works with "make -k".

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, as_expected() shell helper, using_gmake.
- Autoconf/Automake macros referenced in fixtures: AM_EXTRA_RECURSIVE_TARGETS, AC_CONFIG_FILES, AC_SUBST, AC_OUTPUT.
- Generated fixture files or directories observed in the script: Makefile.am, sub1/Makefile.am, sub2/Makefile.am, exp, sub1, sub1/subsub1, sub2, sub2/subsub2, sub3.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as Makefile.am, sub1/Makefile.am, sub2/Makefile.am, exp, sub1, sub1/subsub1.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, grep/diff/test assertions.
- Validates outcomes with assertions including: diff exp got.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- External commands exercised directly: $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- recursive make traversal through SUBDIRS or generated subdirectory makefiles

## Risks
- Behavior differs between GNU make and non-GNU make, so the test contains split code paths or intentionally weaker assertions.
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Uses `./configure` and `make` as the main execution boundary.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
