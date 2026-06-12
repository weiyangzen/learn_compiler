# Research: sources/automake/t/python-too-old.sh

## Purpose
Test detection of too old Python, also forcing the python to use. See also related test 't/python-am-path-missing.sh'.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, py_too_old() shell helper.
- Autoconf/Automake macros referenced in fixtures: AC_INIT, AM_PATH_PYTHON.
- Generated fixture files or directories observed in the script: configure.ac, bin/my-python, bin.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as configure.ac, bin/my-python, bin.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, ./configure, grep/diff/test assertions.
- Validates outcomes with assertions including: grep "whether $1 version is >= 9999\\.9\\.\\.\\. no *$" stdout; grep '[Pp]ython interpreter is too old' stderr.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- Runtime or tool prerequisites declared or implied: python, am_create_testdir=empty.
- External commands exercised directly: $ACLOCAL, $AUTOCONF, ./configure, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- Python installation and byte-compilation path logic

## Risks
- The scenario depends on external tools or interpreters being available and behaving consistently across platforms.
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.
- Generated auxiliary files and ad hoc wrappers can hide environment-specific behavior if the harness changes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Uses `./configure` and `make` as the main execution boundary.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
