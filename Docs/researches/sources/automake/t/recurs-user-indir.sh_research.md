# Research: sources/automake/t/recurs-user-indir.sh

## Purpose
Check that user recursion works with various types of indirections *involved in the definition of the '*-local' targets*: make macros, AC_SUBST'd strings, automake-time file inclusions, automake conditionals...

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh.
- Autoconf/Automake macros referenced in fixtures: AC_SUBST, AC_CONFIG_FILES, AM_EXTRA_RECURSIVE_TARGETS, AM_CONDITIONAL, AC_OUTPUT, AM_FOO_LOCAL.
- Generated fixture files or directories observed in the script: Makefile.am, sub1/Makefile.am, sub1/subsub/Makefile.am, sub2/Makefile.am, sub2/subsub/Makefile.am, sub1, sub1/subsub, sub2, sub2/subsub.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as Makefile.am, sub1/Makefile.am, sub1/subsub/Makefile.am, sub2/Makefile.am, sub2/subsub/Makefile.am, sub1.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, distcheck/distdir, grep/diff/test assertions.
- Validates outcomes with assertions including: test -f foo; test -f sub1/foo; test -f sub1/subsub/foo; test -f sub2/foo; test -f sub2/subsub/foo; test ! -r sub2/subsub/bar.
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
