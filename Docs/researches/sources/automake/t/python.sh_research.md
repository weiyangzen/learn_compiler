# Research: sources/automake/t/python.sh

## Purpose
Test to make sure py_compile and am__py_compile are correctly defined.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, AUTOMAKE_fails.
- Autoconf/Automake macros referenced in fixtures: AM_PATH_PYTHON.
- Generated fixture files or directories observed in the script: Makefile.am, Makefile2.am, Makefile3.am.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as Makefile.am, Makefile2.am, Makefile3.am.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOMAKE, grep/diff/test assertions.
- Validates outcomes with assertions including: grep '^Makefile\.am:1:.* required file.*py-compile' stderr; grep '^py_compile *=' Makefile.in; test -f py-compile; grep "py" Makefile.in Makefile2.in Makefile3.in # For debugging.; test $(grep -c '^py_compile =' $f) -eq 1; test $(grep -c '^am__py_compile =' $f) -eq 1.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- External commands exercised directly: $ACLOCAL, $AUTOMAKE, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- Python installation and byte-compilation path logic

## Risks
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.
- Generated auxiliary files and ad hoc wrappers can hide environment-specific behavior if the harness changes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
