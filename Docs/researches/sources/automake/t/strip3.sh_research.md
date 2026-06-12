# Research: sources/automake/t/strip3.sh

## Purpose
strip3.sh is a focused Automake regression test. The script inspects how install rules pass `STRIP` and related flags through generated install targets. It stages Autoconf inputs using macros such as `AC_PROG_CC`, `AM_PROG_AR`, `AC_PROG_LIBTOOL`, `AC_OUTPUT`. On the Automake side it manipulates variables/rules including `bin_PROGRAMS`, `lib_LTLIBRARIES`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_PROG_CC`, `AM_PROG_AR`, `AC_PROG_LIBTOOL`, `AC_OUTPUT`.
- Important Automake variables or rule knobs: `bin_PROGRAMS`, `lib_LTLIBRARIES`.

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
- Autoconf integration is driven through `AC_PROG_CC`, `AM_PROG_AR`, `AC_PROG_LIBTOOL`, `AC_OUTPUT`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `bin_PROGRAMS`, `lib_LTLIBRARIES`, all of which steer rule expansion in the staged `Makefile.am`.

## Risks
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.
- The scenario relies on external tool behavior such as `strip`, compiler suffix handling, or make suffix rules, which may vary by environment.

## Test/Build Signals
- The script executes `configure`, so it validates generated Autoconf/Automake integration rather than only static `Makefile.in` text.
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- Success is signaled by the scripted command sequence completing without tripping the harness failure helpers.
