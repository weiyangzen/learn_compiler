# Research: sources/automake/t/subst-no-trailing-empty-line.sh

## Purpose
subst-no-trailing-empty-line.sh is a focused Automake regression test. The script validates how `@VAR@` substitutions, `AC_SUBST`, and generated fragments interact with Automake parsing and output generation. It stages Autoconf inputs using macros such as `AC_SUBST`, `AC_OUTPUT`. On the Automake side it manipulates variables/rules including `AUTOMAKE_OPTIONS`, `noinst_PROGRAMS`, `bin_PROGRAMS`, `check_PROGRAMS`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_SUBST`, `AC_OUTPUT`.
- Important Automake variables or rule knobs: `AUTOMAKE_OPTIONS`, `noinst_PROGRAMS`, `bin_PROGRAMS`, `check_PROGRAMS`.
- `run_make` executes the generated testsuite while capturing normalized stdout/stderr for later assertions.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- After generating templates, the script runs `configure` to materialize output files and to verify that generated rules survive an actual configuration pass.
- A final execution phase invokes `make` or `run_make` and inspects resulting logs, summaries, built files, or cleanup effects.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `autoconf`, `automake`, the generated `configure` script.

## Integration Points
- Autoconf integration is driven through `AC_SUBST`, `AC_OUTPUT`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `AUTOMAKE_OPTIONS`, `noinst_PROGRAMS`, `bin_PROGRAMS`, `check_PROGRAMS`, all of which steer rule expansion in the staged `Makefile.am`.
- The primary contract boundary is `Makefile.in`; the script treats specific rule fragments there as the observable API of Automake generation.

## Risks
- The test depends on generated `Makefile.in` shape, which can be brittle across rule refactors that preserve behavior but change formatting.
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.

## Test/Build Signals
- The script executes `configure`, so it validates generated Autoconf/Automake integration rather than only static `Makefile.in` text.
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `$EGREP -n 'ABCD|am__empty' Makefile.in`; `test $($EGREP -c "^[ $tab]*@$v2@ @$v3@[ $tab]*$bs?$" Makefile.in) -eq 3`; `grep '^ *$' t-programs && exit 1`; `run_make test-real-empty`; `run_make test-fake-empty am__empty=X`.
