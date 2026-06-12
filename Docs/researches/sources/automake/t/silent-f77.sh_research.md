# Research: sources/automake/t/silent-f77.sh

## Purpose
Check silent-rules mode for Fortran 77. Keep this ins sync with the sister test 'silent-f90.sh'.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, run_make.
- Autoconf/Automake macros referenced in fixtures: AC_PROG_F77, AC_CONFIG_FILES, AC_OUTPUT, AM_FFLAGS.
- Generated fixture files or directories observed in the script: Makefile.am, sub/Makefile.am, foo.f, sub.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as Makefile.am, sub/Makefile.am, foo.f, sub.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, run_make, grep/diff/test assertions.
- Validates outcomes with assertions including: grep 'mv ' stdout && exit 1; grep 'F77 .*foo\.' stdout; grep 'F77 .*bar\.' stdout; grep 'F77LD .*foo1' stdout; grep 'F77LD .*bar1' stdout; grep 'F77LD .*foo2' stdout.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- Runtime or tool prerequisites declared or implied: fortran77.
- External commands exercised directly: $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, run_make, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- recursive make traversal through SUBDIRS or generated subdirectory makefiles
- silent-rules presentation layer and tool-specific compile/link wrappers

## Risks
- The scenario depends on external tools or interpreters being available and behaving consistently across platforms.
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.
- Generated auxiliary files and ad hoc wrappers can hide environment-specific behavior if the harness changes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Uses `./configure` and `make` as the main execution boundary.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
