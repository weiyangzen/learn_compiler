# Research: sources/automake/t/self-check-cc-no-c-o.sh

## Purpose
Check that our fake "C compiler" that doesn't grasp the '-c' and '-o' command-line options passed together, used to enhance testsuite coverage.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Runs the Autotools/build pipeline through grep/diff/test assertions.
- Validates outcomes with assertions including: test -f foo.o || test -f foo.obj; grep "both '-o' and '-c' seen on the command line" stderr; test ! -e bar.o && test ! -e bar.obj.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- Runtime or tool prerequisites declared or implied: gcc, am_create_testdir=empty.
- External commands exercised directly: grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Integrates a narrowly scoped Automake regression scenario into the common testsuite harness and generated build artifacts.

## Risks
- The scenario depends on external tools or interpreters being available and behaving consistently across platforms.
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
