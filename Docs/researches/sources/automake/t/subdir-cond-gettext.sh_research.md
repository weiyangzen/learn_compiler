# Research: sources/automake/t/subdir-cond-gettext.sh

## Purpose
subdir-cond-gettext.sh is a focused Automake regression test. The script focuses on `SUBDIRS`, recursive configure/make generation, ordering, conditional recursion, or cleaning behavior across nested directories. It stages Autoconf inputs using macros such as `AM_GNU_GETTEXT`, `AM_CONDITIONAL`, `AC_SUBST`. On the Automake side it manipulates variables/rules including `SUBDIRS`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AM_GNU_GETTEXT`, `AM_CONDITIONAL`, `AC_SUBST`.
- Important Automake variables or rule knobs: `SUBDIRS`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `automake`.

## Integration Points
- Autoconf integration is driven through `AM_GNU_GETTEXT`, `AM_CONDITIONAL`, `AC_SUBST`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `SUBDIRS`, all of which steer rule expansion in the staged `Makefile.am`.

## Risks
- Path-sensitive assertions make the coverage vulnerable to platform path conventions, VPATH differences, and timestamp ordering issues.

## Test/Build Signals
- Success is signaled by the scripted command sequence completing without tripping the harness failure helpers.
