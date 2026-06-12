# Research: sources/automake/t/subobj-clean-lt-pr10697.sh

## Purpose
subobj-clean-lt-pr10697.sh is a focused Automake regression test. The script targets `subdir-objects` behavior, renamed object paths, cleanup rules, or VPATH interactions for sources below subdirectories. It stages Autoconf inputs using macros such as `AM_PROG_AR`, `AC_PROG_LIBTOOL`, `AC_PROG_CC`, `AC_OUTPUT`, `AM_TEST_RUNNER_SHELL`. On the Automake side it manipulates variables/rules including `AUTOMAKE_OPTIONS`, `lib_LTLIBRARIES`, `libfoo_la_SOURCES`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AM_PROG_AR`, `AC_PROG_LIBTOOL`, `AC_PROG_CC`, `AC_OUTPUT`, `AM_TEST_RUNNER_SHELL`.
- Important Automake variables or rule knobs: `AUTOMAKE_OPTIONS`, `lib_LTLIBRARIES`, `libfoo_la_SOURCES`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- After generating templates, the script runs `configure` to materialize output files and to verify that generated rules survive an actual configuration pass.
- A final execution phase invokes `make` or `run_make` and inspects resulting logs, summaries, built files, or cleanup effects.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Compiler or language probes are part of the fixture, so the scenario depends on the corresponding Autoconf language support being available.
- Libtool integration is in scope, either via a real libtool setup or a stubbed macro to trigger Automake's libtool branches.

## Integration Points
- Autoconf integration is driven through `AM_PROG_AR`, `AC_PROG_LIBTOOL`, `AC_PROG_CC`, `AC_OUTPUT`, `AM_TEST_RUNNER_SHELL`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `AUTOMAKE_OPTIONS`, `lib_LTLIBRARIES`, `libfoo_la_SOURCES`, all of which steer rule expansion in the staged `Makefile.am`.

## Risks
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.
- Path-sensitive assertions make the coverage vulnerable to platform path conventions, VPATH differences, and timestamp ordering issues.

## Test/Build Signals
- The script executes `configure`, so it validates generated Autoconf/Automake integration rather than only static `Makefile.in` text.
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- Representative assertions in this script include `test ! -e sub$i/$j.o`; `test ! -e sub$i/$j.obj`; `test ! -e sub$i/$j.lo`; `test -f sub$i/$j.c || exit 99 # Sanity check`; `test -f sub1/a.$OBJEXT`.
