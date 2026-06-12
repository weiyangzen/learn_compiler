# Research: sources/automake/t/subst.sh

## Purpose
Test that AC_SUBST($1) does something sensible.  From Ulrich Drepper. The script validates how `@VAR@` substitutions, `AC_SUBST`, and generated fragments interact with Automake parsing and output generation. It stages Autoconf inputs using macros such as `AC_SUBST`, `AC_DEFUN`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_SUBST`, `AC_DEFUN`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `automake`.

## Integration Points
- Autoconf integration is driven through `AC_SUBST`, `AC_DEFUN`, which determines which generated rules and substitutions Automake emits.
- The primary contract boundary is `Makefile.in`; the script treats specific rule fragments there as the observable API of Automake generation.

## Risks
- The test depends on generated `Makefile.in` shape, which can be brittle across rule refactors that preserve behavior but change formatting.

## Test/Build Signals
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `grep '^\$1' Makefile.in && exit 1`.
