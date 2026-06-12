# Research: sources/automake/t/primary2.sh

## Purpose
Test to make sure errors in am_install_var work.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, AUTOMAKE_fails.
- Autoconf/Automake macros referenced in fixtures: AC_PROG_CC.
- Generated fixture files or directories observed in the script: Makefile.am.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as Makefile.am.
- Runs the Autotools/build pipeline through $ACLOCAL, grep/diff/test assertions.
- Validates outcomes with assertions including: grep 'EXTRA_PROGRAMS.*configure substitution' stderr.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- External commands exercised directly: $ACLOCAL, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts

## Risks
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
