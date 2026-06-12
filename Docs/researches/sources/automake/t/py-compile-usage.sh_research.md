# Research: sources/automake/t/py-compile-usage.sh

## Purpose
Test 'py-compile --help', 'py-compile --version', and that 'py-compile' correctly complains on wrong usage.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, fatal_.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Runs the Autotools/build pipeline through grep/diff/test assertions.
- Validates outcomes with assertions including: test -s stderr && { cat stderr >&2; exit 1; }; grep '^Usage: py-compile .' stdout; test $(wc -l <stdout) -eq 1; grep "^py-compile: unrecognized option '$opt'" stderr; grep "^Try 'py-compile --help' for more information" stderr; grep "^py-compile: option '$opt' requires an argument" stderr.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- Runtime or tool prerequisites declared or implied: python.
- External commands exercised directly: grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Python installation and byte-compilation path logic

## Risks
- The scenario depends on external tools or interpreters being available and behaving consistently across platforms.
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.
- Generated auxiliary files and ad hoc wrappers can hide environment-specific behavior if the harness changes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
