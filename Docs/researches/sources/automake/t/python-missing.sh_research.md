# Research: sources/automake/t/python-missing.sh

## Purpose
Test detection of missing Python. See also related test t/python-am-path-missing-2.sh (which requires an actual python program).

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh.
- Autoconf/Automake macros referenced in fixtures: AC_INIT, AC_OUTPUT, AM_PATH_PYTHON.
- Generated fixture files or directories observed in the script: configure.ac.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as configure.ac.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, ./configure, grep/diff/test assertions.
- Validates outcomes with assertions including: grep 'no suitable Python interpreter found' stderr; test x"$(cat py)" = x:.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- Runtime or tool prerequisites declared or implied: am_create_testdir=empty.
- External commands exercised directly: $ACLOCAL, $AUTOCONF, ./configure, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- Python installation and byte-compilation path logic

## Risks
- The script is timestamp-sensitive; it relies on explicit sleeps or ordered rebuilds to avoid false positives or false negatives.
- The scenario depends on external tools or interpreters being available and behaving consistently across platforms.
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.
- Generated auxiliary files and ad hoc wrappers can hide environment-specific behavior if the harness changes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Uses `./configure` and `make` as the main execution boundary.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
