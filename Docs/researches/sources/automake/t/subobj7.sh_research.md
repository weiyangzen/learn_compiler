# Research: sources/automake/t/subobj7.sh

## Purpose
Test to make sure AM_CFLAGS appears in subdir compilation rule. Report from Steve M. Robbins. The script targets `subdir-objects` behavior, renamed object paths, cleanup rules, or VPATH interactions for sources below subdirectories. It stages Autoconf inputs using macros such as `AM_CFLAGS`, `AC_PROG_CC`, `AC_OUTPUT`. On the Automake side it manipulates variables/rules including `AM_CFLAGS`, `AUTOMAKE_OPTIONS`, `bin_PROGRAMS`, `wish_SOURCES`, `wish_CFLAGS`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AM_CFLAGS`, `AC_PROG_CC`, `AC_OUTPUT`.
- Important Automake variables or rule knobs: `AM_CFLAGS`, `AUTOMAKE_OPTIONS`, `bin_PROGRAMS`, `wish_SOURCES`, `wish_CFLAGS`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `automake`.
- Compiler or language probes are part of the fixture, so the scenario depends on the corresponding Autoconf language support being available.

## Integration Points
- Autoconf integration is driven through `AM_CFLAGS`, `AC_PROG_CC`, `AC_OUTPUT`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `AM_CFLAGS`, `AUTOMAKE_OPTIONS`, `bin_PROGRAMS`, `wish_SOURCES`, `wish_CFLAGS`, all of which steer rule expansion in the staged `Makefile.am`.
- The primary contract boundary is `Makefile.in`; the script treats specific rule fragments there as the observable API of Automake generation.

## Risks
- The test depends on generated `Makefile.in` shape, which can be brittle across rule refactors that preserve behavior but change formatting.
- Path-sensitive assertions make the coverage vulnerable to platform path conventions, VPATH differences, and timestamp ordering issues.

## Test/Build Signals
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `grep wish_CFLAGS Makefile.in && exit 1`.
