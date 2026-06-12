# Research: sources/automake/t/recurs-user2.sh

## Purpose
Check that user recursion can be made to work when $(SUBDIRS) are not "strictly" nested, as in e.g.: SUBDIRS = src external/lib external/tests with no Makefile in 'external'.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh.
- Autoconf/Automake macros referenced in fixtures: AC_CONFIG_FILES, AM_EXTRA_RECURSIVE_TARGETS, AC_OUTPUT.
- Generated fixture files or directories observed in the script: Makefile.am, sub1/Makefile.am, sub3/subsub/Makefile.am, sub4/subsub/Makefile.am, sub1, sub2, sub3, sub4, sub3/subsub, sub4/subsub.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as Makefile.am, sub1/Makefile.am, sub3/subsub/Makefile.am, sub4/subsub/Makefile.am, sub1, sub2.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, distcheck/distdir, grep/diff/test assertions.
- Validates outcomes with assertions including: test: foo; grep _rootdir_ foo; grep ':sub1:' sub1/foo; grep ',sub1,' sub1/bar; test ! -r sub2/foo; test ! -r sub3/foo.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- External commands exercised directly: $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, distcheck/distdir, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- recursive make traversal through SUBDIRS or generated subdirectory makefiles
- distribution checks via distdir/distcheck

## Risks
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Uses `./configure` and `make` as the main execution boundary.
- Includes packaging or distribution validation through `distcheck` or `distdir`.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
