# Research: sources/automake/t/subobj-objname-clash.sh

## Purpose
Make sure that object names don't clash when using subdir-objects. The check is done for clashing programs, clashing libraries and a program that clashes with a library The script targets `subdir-objects` behavior, renamed object paths, cleanup rules, or VPATH interactions for sources below subdirectories. It stages Autoconf inputs using macros such as `AC_PROG_CC`, `AC_PROG_RANLIB`, `AC_OUTPUT`. On the Automake side it manipulates variables/rules including `AUTOMAKE_OPTIONS`, `noinst_PROGRAMS`, `foo_SOURCES`, `foo_CPPFLAGS`, `src_foo_CPPFLAGS`, `src_foo_SOURCES`.

## Important APIs/Data Structures
- Local shell helpers: `foo()`, `main()`.
- Autoconf/Automake macros in the fixture: `AC_PROG_CC`, `AC_PROG_RANLIB`, `AC_OUTPUT`.
- Important Automake variables or rule knobs: `AUTOMAKE_OPTIONS`, `noinst_PROGRAMS`, `foo_SOURCES`, `foo_CPPFLAGS`, `src_foo_CPPFLAGS`, `src_foo_SOURCES`, `bar_SOURCES`, `src_bar_SOURCES`, `libbar_a_SOURCES`, `libbar_a_CPPFLAGS`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- Local helper functions (`foo`, `main`) encapsulate repeated assertions or fixture generation before the main scenario executes.
- After generating templates, the script runs `configure` to materialize output files and to verify that generated rules survive an actual configuration pass.
- A final execution phase invokes `make` or `run_make` and inspects resulting logs, summaries, built files, or cleanup effects.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Compiler or language probes are part of the fixture, so the scenario depends on the corresponding Autoconf language support being available.

## Integration Points
- Autoconf integration is driven through `AC_PROG_CC`, `AC_PROG_RANLIB`, `AC_OUTPUT`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `AUTOMAKE_OPTIONS`, `noinst_PROGRAMS`, `foo_SOURCES`, `foo_CPPFLAGS`, `src_foo_CPPFLAGS`, `src_foo_SOURCES`, `bar_SOURCES`, `src_bar_SOURCES`, all of which steer rule expansion in the staged `Makefile.am`.

## Risks
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.
- Path-sensitive assertions make the coverage vulnerable to platform path conventions, VPATH differences, and timestamp ordering issues.

## Test/Build Signals
- The script executes `configure`, so it validates generated Autoconf/Automake integration rather than only static `Makefile.in` text.
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- Success is signaled by the scripted command sequence completing without tripping the harness failure helpers.
