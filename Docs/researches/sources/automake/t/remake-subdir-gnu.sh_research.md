# Research: sources/automake/t/remake-subdir-gnu.sh

## Purpose
Check that remake rules works from subdirectories, even using 'GNUmakefile' as makefiles name. This obviously requires GNU make. See also the other similar tests 'remake-subdir*.sh', and the related test 'aclocal5.sh'

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, debug_info() shell helper.
- Autoconf/Automake macros referenced in fixtures: AC_INIT, AM_INIT_AUTOMAKE, AC_CONFIG_FILES, AC_SUBST, AC_OUTPUT.
- Generated fixture files or directories observed in the script: configure.ac, GNUmakefile.am, sub.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as configure.ac, GNUmakefile.am, sub.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, grep/diff/test assertions.
- Validates outcomes with assertions including: grep -i magic configure GNUmakefile.in GNUmakefile \.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- Runtime or tool prerequisites declared or implied: GNUmake.
- External commands exercised directly: $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- recursive make traversal through SUBDIRS or generated subdirectory makefiles

## Risks
- The script is timestamp-sensitive; it relies on explicit sleeps or ordered rebuilds to avoid false positives or false negatives.
- Behavior differs between GNU make and non-GNU make, so the test contains split code paths or intentionally weaker assertions.
- The scenario depends on external tools or interpreters being available and behaving consistently across platforms.
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Uses `./configure` and `make` as the main execution boundary.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
