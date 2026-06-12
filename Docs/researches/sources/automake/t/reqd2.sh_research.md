# Research: sources/automake/t/reqd2.sh

## Purpose
Regression test for a bug reported by Andrew Suffield. (Automake goes wild and try to rerun itself more than two time to fix the Makefiles.)

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, AUTOMAKE_fails.
- Autoconf/Automake macros referenced in fixtures: AC_INIT, AC_CONFIG_AUX_DIR, AM_INIT_AUTOMAKE, AC_CONFIG_FILES, AC_PROG_CC, AM_PROG_AR, AM_PROG_LIBTOOL, AC_OUTPUT.
- Generated fixture files or directories observed in the script: configure.ac, main/Makefile.am, autoconf, main.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as configure.ac, main/Makefile.am, autoconf, main.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, grep/diff/test assertions.
- Validates outcomes with assertions including: test -f autoconf/ltmain.sh # Sanity check.; grep '^configure\.ac:7:.* required file.*autoconf/ltmain\.sh' stderr.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- Runtime or tool prerequisites declared or implied: 'libtoolize'.
- External commands exercised directly: $ACLOCAL, $AUTOCONF, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- recursive make traversal through SUBDIRS or generated subdirectory makefiles

## Risks
- The scenario depends on external tools or interpreters being available and behaving consistently across platforms.
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.
- Generated auxiliary files and ad hoc wrappers can hide environment-specific behavior if the harness changes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
