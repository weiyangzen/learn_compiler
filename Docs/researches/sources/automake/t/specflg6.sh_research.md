# Research: sources/automake/t/specflg6.sh

## Purpose
Regression test for multiple rules being generated for each target when conditionals are present. From Richard Boulton. The script checks that target-specific flags trigger renamed objects or stable rule generation even when conditionals and dummy flag expansions are involved. It stages Autoconf inputs using macros such as `AC_PROG_CC`, `AM_CONDITIONAL`. On the Automake side it manipulates variables/rules including `bin_PROGRAMS`, `foo_CFLAGS`, `foo_SOURCES`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_PROG_CC`, `AM_CONDITIONAL`.
- Important Automake variables or rule knobs: `bin_PROGRAMS`, `foo_CFLAGS`, `foo_SOURCES`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `automake`.
- Compiler or language probes are part of the fixture, so the scenario depends on the corresponding Autoconf language support being available.

## Integration Points
- Autoconf integration is driven through `AC_PROG_CC`, `AM_CONDITIONAL`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `bin_PROGRAMS`, `foo_CFLAGS`, `foo_SOURCES`, all of which steer rule expansion in the staged `Makefile.am`.
- The primary contract boundary is `Makefile.in`; the script treats specific rule fragments there as the observable API of Automake generation.

## Risks
- The script is intentionally minimal, so it covers one narrow regression surface and may miss adjacent interactions outside this staged project shape.

## Test/Build Signals
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `test "x$uncondval" = "x$condval"`.
