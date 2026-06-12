# Research: sources/automake/t/remake-subdir-long-time.sh

## Purpose
Check that remake rules from subdirectories do not hang or cycle endlessly, even with build systems that takes several seconds to rebuild the Makefiles. This test tries to ensure a long-enough rebuild time by introducing an explicit delay in the build process. Suggestion by Ralf Wildenhues.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, fatal_, run_make.
- Autoconf/Automake macros referenced in fixtures: AC_INIT, AM_INIT_AUTOMAKE, AC_CONFIG_FILES, AC_SUBST, AC_OUTPUT.
- Generated fixture files or directories observed in the script: configure.ac, bin/automake, bin/aclocal, sub, bin.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as configure.ac, bin/automake, bin/aclocal, sub, bin.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, run_make, grep/diff/test assertions.
- Validates outcomes with assertions including: test -f automake-has-run; test -f aclocal-has-run; grep -i magic configure Makefile.in Makefile sub/Makefile.in sub/Makefile.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- External commands exercised directly: $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, run_make, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- recursive make traversal through SUBDIRS or generated subdirectory makefiles

## Risks
- The script is timestamp-sensitive; it relies on explicit sleeps or ordered rebuilds to avoid false positives or false negatives.
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.
- Generated auxiliary files and ad hoc wrappers can hide environment-specific behavior if the harness changes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Uses `./configure` and `make` as the main execution boundary.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
