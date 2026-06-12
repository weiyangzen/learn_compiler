# Research: sources/automake/t/tags.sh

## Purpose
Test for bug reported by Harlan Stenn: the tags target doesn't work when there are only headers in a directory. The script exercises tag-related rules such as `tags`, `ctags`, `etags`, or path handling for generated tag targets.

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
- The primary contract boundary is `Makefile.in`; the script treats specific rule fragments there as the observable API of Automake generation.

## Risks
- The test depends on generated `Makefile.in` shape, which can be brittle across rule refactors that preserve behavior but change formatting.

## Test/Build Signals
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `grep '^ID:' Makefile.in`.
