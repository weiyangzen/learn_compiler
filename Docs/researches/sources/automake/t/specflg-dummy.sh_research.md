# Research: sources/automake/t/specflg-dummy.sh

## Purpose
Check that even "dummy" per-target flags triggers the use of renamed objects.  I.e., a definition like 'foo_CFLAGS = $(AM_CFLAGS)' should always cause Automake to trigger the semantics for per-target CFLAGS, even if AM_CFLAGS is undefined. Similarly for other *FLAGS variables (CXXFLAGS, YFLAGS, LDFLAGS, ...) The script checks that target-specific flags trigger renamed objects or stable rule generation even when conditionals and dummy flag expansions are involved. It stages Autoconf inputs using macros such as `AM_CFLAGS`, `AC_DEFUN`, `AC_PROG_LIBTOOL`, `AC_SUBST`, `AC_PROG_CC`. On the Automake side it manipulates variables/rules including `foo_CFLAGS`, `AM_CFLAGS`, `bin_PROGRAMS`, `lib_LIBRARIES`, `lib_LTLIBRARIES`, `prog1_SOURCES`.

## Important APIs/Data Structures
- Local shell helpers: `add_match()`, `do_check()`.
- Autoconf/Automake macros in the fixture: `AM_CFLAGS`, `AC_DEFUN`, `AC_PROG_LIBTOOL`, `AC_SUBST`, `AC_PROG_CC`, `AC_PROG_CXX`, `AC_PROG_YACC`, `AC_PROG_LEX`, `AC_PROG_F77`, `AC_PROG_FC`.
- Important Automake variables or rule knobs: `foo_CFLAGS`, `AM_CFLAGS`, `bin_PROGRAMS`, `lib_LIBRARIES`, `lib_LTLIBRARIES`, `prog1_SOURCES`, `prog1_CFLAGS`, `prog2_SOURCES`, `prog2_CPPFLAGS`, `AM_CPPFLAGS`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- Local helper functions (`add_match`, `do_check`) encapsulate repeated assertions or fixture generation before the main scenario executes.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `automake`.
- Compiler or language probes are part of the fixture, so the scenario depends on the corresponding Autoconf language support being available.
- Libtool integration is in scope, either via a real libtool setup or a stubbed macro to trigger Automake's libtool branches.

## Integration Points
- Autoconf integration is driven through `AM_CFLAGS`, `AC_DEFUN`, `AC_PROG_LIBTOOL`, `AC_SUBST`, `AC_PROG_CC`, `AC_PROG_CXX`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `foo_CFLAGS`, `AM_CFLAGS`, `bin_PROGRAMS`, `lib_LIBRARIES`, `lib_LTLIBRARIES`, `prog1_SOURCES`, `prog1_CFLAGS`, `prog2_SOURCES`, all of which steer rule expansion in the staged `Makefile.am`.
- The primary contract boundary is `Makefile.in`; the script treats specific rule fragments there as the observable API of Automake generation.

## Risks
- The script is intentionally minimal, so it covers one narrow regression surface and may miss adjacent interactions outside this staged project shape.

## Test/Build Signals
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `$FGREP "$string" Makefile.in`.
