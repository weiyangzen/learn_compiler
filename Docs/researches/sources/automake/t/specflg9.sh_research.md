# Research: sources/automake/t/specflg9.sh

## Purpose
specflg9.sh is a focused Automake regression test. The script checks that target-specific flags trigger renamed objects or stable rule generation even when conditionals and dummy flag expansions are involved. It stages Autoconf inputs using macros such as `AC_PROG_CC`, `AC_OUTPUT`, `AM_CFLAGS`. On the Automake side it manipulates variables/rules including `AUTOMAKE_OPTIONS`, `bin_PROGRAMS`, `zzfoo_SOURCES`, `zzbar_SOURCES`, `zzbar_CPPFLAGS`, `AM_CFLAGS`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_PROG_CC`, `AC_OUTPUT`, `AM_CFLAGS`.
- Important Automake variables or rule knobs: `AUTOMAKE_OPTIONS`, `bin_PROGRAMS`, `zzfoo_SOURCES`, `zzbar_SOURCES`, `zzbar_CPPFLAGS`, `AM_CFLAGS`, `zzfoo_CFLAGS`, `zzfoo_CPPFLAGS`, `zzbar_CFLAGS`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `automake`.
- Compiler or language probes are part of the fixture, so the scenario depends on the corresponding Autoconf language support being available.

## Integration Points
- Autoconf integration is driven through `AC_PROG_CC`, `AC_OUTPUT`, `AM_CFLAGS`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `AUTOMAKE_OPTIONS`, `bin_PROGRAMS`, `zzfoo_SOURCES`, `zzbar_SOURCES`, `zzbar_CPPFLAGS`, `AM_CFLAGS`, `zzfoo_CFLAGS`, `zzfoo_CPPFLAGS`, all of which steer rule expansion in the staged `Makefile.am`.
- The primary contract boundary is `Makefile.in`; the script treats specific rule fragments there as the observable API of Automake generation.

## Risks
- The script is intentionally minimal, so it covers one narrow regression surface and may miss adjacent interactions outside this staged project shape.

## Test/Build Signals
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `$FGREP '$(AM_CFLAGS)' Makefile.in`; `$FGREP '$(zzfoo_CFLAGS)' Makefile.in && exit 1`; `$FGREP '$(zzfoo_CPPFLAGS)' Makefile.in && exit 1`; `$FGREP '$(zzbar_CFLAGS)' Makefile.in && exit 1`; `$FGREP '$(zzbar_CPPFLAGS)' Makefile.in`.
