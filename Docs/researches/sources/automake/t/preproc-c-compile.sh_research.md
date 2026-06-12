# Research: sources/automake/t/preproc-c-compile.sh

## Purpose
Test pre-processing substitutions '%reldir%' and '%canon_reldir%' with C compilation and subdir objects.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, cross_compiling.
- Autoconf/Automake macros referenced in fixtures: AC_PROG_CC, AM_PROG_CC_C_O, AC_CONFIG_FILES, AC_OUTPUT.
- Generated fixture files or directories observed in the script: Makefile.am, zot/Makefile.am, local.mk, foo, foo/bar, foo/foobar, zot.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as Makefile.am, zot/Makefile.am, local.mk, foo, foo/bar, foo/foobar.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, distcheck/distdir, grep/diff/test assertions.
- Validates outcomes with assertions including: test '$(mumble_SOURCES)' = one.c; test '$(foo_mumble2_SOURCES)' = foo/one.c; test '$(foo_bar_mumble_SOURCES)' = foo/bar/one.c; test '$(foo_foobar_mumble_SOURCES)' = foo/foobar/one.c; test -f mumble$(EXEEXT); test -f foo/mumble2$(EXEEXT).
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- Runtime or tool prerequisites declared or implied: cc.
- External commands exercised directly: $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, distcheck/distdir, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- recursive make traversal through SUBDIRS or generated subdirectory makefiles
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
