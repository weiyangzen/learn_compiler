# Research: sources/automake/t/symlink2.sh

## Purpose
Test to make sure that 'automake -a' redirects dangling symlinks. The script checks how generated rules behave when source or build inputs travel through symlinks.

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
- Representative assertions in this script include `test -f install-sh`; `test ! -e Zardoz`.
