# Research: sources/automake/t/stdlib2.sh

## Purpose
Check for AM_LDFLAGS = -module Report from Kevin P. Fleming. The script is a focused shell regression test that stages a minimal Automake project and verifies one specific generation or parser behavior. It stages Autoconf inputs using macros such as `AM_LDFLAGS`, `AC_PROG_CC`, `AM_PROG_AR`, `AC_PROG_LIBTOOL`, `AC_OUTPUT`. On the Automake side it manipulates variables/rules including `AM_LDFLAGS`, `lib_LTLIBRARIES`, `nonstandard_la_SOURCES`, `nonstandard_la_LDFLAGS`, `foo_LDFLAGS`, `nonstandard_SOURCES`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AM_LDFLAGS`, `AC_PROG_CC`, `AM_PROG_AR`, `AC_PROG_LIBTOOL`, `AC_OUTPUT`.
- Important Automake variables or rule knobs: `AM_LDFLAGS`, `lib_LTLIBRARIES`, `nonstandard_la_SOURCES`, `nonstandard_la_LDFLAGS`, `foo_LDFLAGS`, `nonstandard_SOURCES`.
- `AUTOMAKE_fails`/`AUTOCONF_fails` are used as negative-path APIs: failure itself is expected output, not an exceptional condition.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- The central branch expects a generator failure first, captures `stderr`, and verifies that the diagnostic points at the intended malformed construct.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `automake`.
- Compiler or language probes are part of the fixture, so the scenario depends on the corresponding Autoconf language support being available.
- Libtool integration is in scope, either via a real libtool setup or a stubbed macro to trigger Automake's libtool branches.

## Integration Points
- Autoconf integration is driven through `AM_LDFLAGS`, `AC_PROG_CC`, `AM_PROG_AR`, `AC_PROG_LIBTOOL`, `AC_OUTPUT`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `AM_LDFLAGS`, `lib_LTLIBRARIES`, `nonstandard_la_SOURCES`, `nonstandard_la_LDFLAGS`, `foo_LDFLAGS`, `nonstandard_SOURCES`, all of which steer rule expansion in the staged `Makefile.am`.
- The primary contract boundary is `Makefile.in`; the script treats specific rule fragments there as the observable API of Automake generation.

## Risks
- Diagnostics are matched by exact or near-exact text, so benign wording changes can break the test without a semantic regression.
- The test depends on generated `Makefile.in` shape, which can be brittle across rule refactors that preserve behavior but change formatting.

## Test/Build Signals
- Negative-path coverage is present via expected tool failure and stderr inspection.
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `AUTOMAKE_fails --add-missing --gnu`; `grep 'Makefile.am:2:.*nonstandard.la.*standard libtool library name' stderr`; `grep 'Makefile.am:2:.*libnonstandard.la' stderr`; `AUTOMAKE_fails --add-missing --gnu -Wno-gnu`; `grep 'Makefile.am:2:.*nonstandard.la.*standard libtool library name' stderr`.
