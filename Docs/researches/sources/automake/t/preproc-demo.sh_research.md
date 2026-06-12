# Research: sources/automake/t/preproc-demo.sh

## Purpose
Demo of a package using pre-processing substitutions '%reldir%' and '%canon_reldir%', and their respective shorthands '%D%' and '%C%'.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, cross_compiling, run_make, count_test_results.
- Autoconf/Automake macros referenced in fixtures: AC_INIT, AC_CONFIG_AUX_DIR, AM_INIT_AUTOMAKE, AM_CONDITIONAL, AC_CONFIG_FILES, AC_PROG_CC, AM_PROG_CC_C_O, AM_PROG_AR, AC_PROG_RANLIB, AC_OUTPUT, AM_CPPFLAGS, AM_TESTS_ENVIRONMENT.
- Generated fixture files or directories observed in the script: configure.ac, Makefile.am, src/progs.am, src/hello.c, lib/gnulib.am, lib/safe-print.c, lib/safe-print.h, lib/tests/gnulib-check.am, lib/tests/safe-print-test.c, tests/check.am, tests/hello.sh, tests/built.sh.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as configure.ac, Makefile.am, src/progs.am, src/hello.c, lib/gnulib.am, lib/safe-print.c.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, run_make, distcheck/distdir, grep/diff/test assertions.
- Validates outcomes with assertions including: test "`hello`" = 'Hello, World!' || exit 1; test -n "$PROGDIR" || exit 99; test -f "$PROGDIR/hello$EXEEXT" || exit 1; test -x "$PROGDIR/hello$EXEEXT" || exit 1; test -f "$PROGDIR/goodbye$EXEEXT" || exit 1; test -x "$PROGDIR/goodbye$EXEEXT" || exit 1.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- Runtime or tool prerequisites declared or implied: cc, am_create_testdir=empty.
- External commands exercised directly: $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, run_make, distcheck/distdir, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- distribution checks via distdir/distcheck
- preprocessing of included make fragments through %reldir% and %canon_reldir%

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
