# Research: sources/automake/t/primary-prefix-couples-force-valid.sh

## Purpose
Check that a user who wants to use an invalid prefix/primary combination can do so with a proper workaround. For example, this: lib_PROGRAMS = foo is expected to cause an automake error, but this: bardir = $(libdir) bar_PROGRAMS = foo should work.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, fatal_.
- Autoconf/Automake macros referenced in fixtures: AC_PROG_CC, AM_PROG_AR, AC_PROG_RANLIB, AC_OUTPUT.
- Generated fixture files or directories observed in the script: Makefile.am, foo.c, libquux.c.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as Makefile.am, foo.c, libquux.c.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, distcheck/distdir, grep/diff/test assertions.
- Validates outcomes with assertions including: test:; test -f '$(libdir)/foo$(EXEEXT)'; test -x '$(libdir)/foo$(EXEEXT)'; test -f '$(bindir)/libquux.a'; test -f '$(libexecdir)/bar.h'; test ! -x '$(libexecdir)/bar.h'; \.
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
- The scenario depends on external tools or interpreters being available and behaving consistently across platforms.
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Uses `./configure` and `make` as the main execution boundary.
- Includes packaging or distribution validation through `distcheck` or `distdir`.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
