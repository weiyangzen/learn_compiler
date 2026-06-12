# Research: sources/automake/t/preproc-basics.sh

## Purpose
Shell regression test for Automake behavior.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, check() shell helper, fatal_.
- Autoconf/Automake macros referenced in fixtures: AC_CONFIG_FILES, AC_OUTPUT.
- Generated fixture files or directories observed in the script: Makefile.am, zot/Makefile.am, local.mk, top.mk, reltop.mk, foo, foo/bar, foo/foobar, zot.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as Makefile.am, zot/Makefile.am, local.mk, top.mk, reltop.mk, foo.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, grep/diff/test assertions.
- Validates outcomes with assertions including: test-%reldir%:; test '%reldir%' = foo && test '%reldir%' = foo; test '%D%' = foo && test '%D%' = foo; test '%canon_reldir%' = foo && test '%C%' = foo; test $# -eq 2 || fatal_ "made_into(): bad usage".
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- External commands exercised directly: $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- preprocessing of included make fragments through %reldir% and %canon_reldir%

## Risks
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Uses `./configure` and `make` as the main execution boundary.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
