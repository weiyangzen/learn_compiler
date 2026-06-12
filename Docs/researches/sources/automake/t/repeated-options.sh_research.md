# Research: sources/automake/t/repeated-options.sh

## Purpose
Check that automake does not complain on repeated options, nor generate broken or incorrect makefiles.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh.
- Autoconf/Automake macros referenced in fixtures: AC_INIT, AM_INIT_AUTOMAKE, AC_PROG_CC, AC_CONFIG_FILES, AC_OUTPUT.
- Generated fixture files or directories observed in the script: configure.ac, Makefile.am, foo.test, sub/foo.c, sub.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as configure.ac, Makefile.am, foo.test, sub/foo.c, sub.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, distcheck/distdir, grep/diff/test assertions.
- Validates outcomes with assertions including: test-build:; test -f sub/foo.$(OBJEXT); test -f sub/foo$(EXEEXT); test -f sub/foo$EXEEXT && test -x sub/foo$EXEEXT; test -s stderr && { cat stderr >&2; exit 1; }; test -f foo.log.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- Runtime or tool prerequisites declared or implied: 'cc bzip2'.
- External commands exercised directly: $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, distcheck/distdir, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- recursive make traversal through SUBDIRS or generated subdirectory makefiles
- distribution checks via distdir/distcheck

## Risks
- The scenario depends on external tools or interpreters being available and behaving consistently across platforms.
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.
- Generated auxiliary files and ad hoc wrappers can hide environment-specific behavior if the harness changes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Uses `./configure` and `make` as the main execution boundary.
- Includes packaging or distribution validation through `distcheck` or `distdir`.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
