# Research: sources/automake/t/spell3.sh

## Purpose
Test to make sure some internal _DEPENDENCIES variables don't cause errors. The script deliberately misspells Automake variables or prefixes to verify diagnostics and typo recovery.

## Important APIs/Data Structures
- The script mostly uses the shared shell harness API and simple heredoc-built fixture files rather than complex internal data structures.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `automake`.

## Integration Points

## Risks
- The script is intentionally minimal, so it covers one narrow regression surface and may miss adjacent interactions outside this staged project shape.

## Test/Build Signals
- Success is signaled by the scripted command sequence completing without tripping the harness failure helpers.
