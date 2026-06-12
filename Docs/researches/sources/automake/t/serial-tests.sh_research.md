# Research: sources/automake/t/serial-tests.sh

## Purpose
Option 'serial-tests'.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, lacks_parallel_tests() shell helper, has_parallel_tests() shell helper.
- Autoconf/Automake macros referenced in fixtures: AC_INIT, AM_INIT_AUTOMAKE, AC_CONFIG_FILES, AC_CONFIG_AUX_DIR.
- Generated fixture files or directories observed in the script: one/configure.ac, two/configure.ac, one, two, config.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as one/configure.ac, two/configure.ac, one, two, config.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOMAKE, grep/diff/test assertions.
- Validates outcomes with assertions including: grep 'recheck.*:' $1 && exit 1; grep '^check-TESTS: \$(TESTS)$' $1; grep '^\$(TEST_SUITE_LOG): \$(TEST_LOGS)$' $1; grep '^\.test\.log:$' $1; grep TEST Makefile.in # For debugging.; test ! -e test-driver.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- Runtime or tool prerequisites declared or implied: am_create_testdir=empty.
- External commands exercised directly: $ACLOCAL, $AUTOMAKE, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts

## Risks
- The scenario depends on external tools or interpreters being available and behaving consistently across platforms.
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.
- Generated auxiliary files and ad hoc wrappers can hide environment-specific behavior if the harness changes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
