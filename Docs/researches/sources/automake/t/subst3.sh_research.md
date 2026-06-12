# Research: sources/automake/t/subst3.sh

## Purpose
Test installation with substitutions.  This test is based on 'nobase.sh'. The script validates how `@VAR@` substitutions, `AC_SUBST`, and generated fragments interact with Automake parsing and output generation. It stages Autoconf inputs using macros such as `AC_PROG_CC`, `AM_PROG_AR`, `AC_PROG_RANLIB`, `AC_SUBST`, `AC_OUTPUT`. On the Automake side it manipulates variables/rules including `sub_base_SOURCES`, `sub_nobase_SOURCES`, `sub_libbase_a_SOURCES`, `sub_libnobase_a_SOURCES`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_PROG_CC`, `AM_PROG_AR`, `AC_PROG_RANLIB`, `AC_SUBST`, `AC_OUTPUT`.
- Important Automake variables or rule knobs: `sub_base_SOURCES`, `sub_nobase_SOURCES`, `sub_libbase_a_SOURCES`, `sub_libnobase_a_SOURCES`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- After generating templates, the script runs `configure` to materialize output files and to verify that generated rules survive an actual configuration pass.
- A final execution phase invokes `make` or `run_make` and inspects resulting logs, summaries, built files, or cleanup effects.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`, the generated out-of-tree `configure` script.
- Compiler or language probes are part of the fixture, so the scenario depends on the corresponding Autoconf language support being available.

## Integration Points
- Autoconf integration is driven through `AC_PROG_CC`, `AM_PROG_AR`, `AC_PROG_RANLIB`, `AC_SUBST`, `AC_OUTPUT`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `sub_base_SOURCES`, `sub_nobase_SOURCES`, `sub_libbase_a_SOURCES`, `sub_libnobase_a_SOURCES`, all of which steer rule expansion in the staged `Makefile.am`.

## Risks
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.

## Test/Build Signals
- The script executes `configure`, so it validates generated Autoconf/Automake integration rather than only static `Makefile.in` text.
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- Representative assertions in this script include `test   -f inst/foo/sub/nobase.h`; `test ! -f inst/foo/nobase.h`; `test   -f inst/foo/base.h`; `test   -f inst/foo/sub/nobase.dat`; `test ! -f inst/foo/nobase.dat`.
