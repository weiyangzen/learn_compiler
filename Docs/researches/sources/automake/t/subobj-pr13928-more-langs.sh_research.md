# Research: sources/automake/t/subobj-pr13928-more-langs.sh

## Purpose
subobj-pr13928-more-langs.sh is a focused Automake regression test. The script targets `subdir-objects` behavior, renamed object paths, cleanup rules, or VPATH interactions for sources below subdirectories. It stages Autoconf inputs using macros such as `AC_PROG_CC`, `AC_PROG_CXX`, `AC_PROG_F77`, `AC_PROG_FC`, `AM_CONDITIONAL`. On the Automake side it manipulates variables/rules including `AUTOMAKE_OPTIONS`, `SUBDIRS`, `noinst_PROGRAMS`, `test_SOURCES`, `test2_SOURCES`, `bin_PROGRAMS`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_PROG_CC`, `AC_PROG_CXX`, `AC_PROG_F77`, `AC_PROG_FC`, `AM_CONDITIONAL`, `AC_CONFIG_FILES`, `AC_OUTPUT`.
- Important Automake variables or rule knobs: `AUTOMAKE_OPTIONS`, `SUBDIRS`, `noinst_PROGRAMS`, `test_SOURCES`, `test2_SOURCES`, `bin_PROGRAMS`, `foo_SOURCES`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- After generating templates, the script runs `configure` to materialize output files and to verify that generated rules survive an actual configuration pass.
- A final execution phase invokes `make` or `run_make` and inspects resulting logs, summaries, built files, or cleanup effects.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `autoconf`, `automake`, the generated out-of-tree `configure` script, `make`.
- Compiler or language probes are part of the fixture, so the scenario depends on the corresponding Autoconf language support being available.

## Integration Points
- Autoconf integration is driven through `AC_PROG_CC`, `AC_PROG_CXX`, `AC_PROG_F77`, `AC_PROG_FC`, `AM_CONDITIONAL`, `AC_CONFIG_FILES`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `AUTOMAKE_OPTIONS`, `SUBDIRS`, `noinst_PROGRAMS`, `test_SOURCES`, `test2_SOURCES`, `bin_PROGRAMS`, `foo_SOURCES`, all of which steer rule expansion in the staged `Makefile.am`.
- The primary contract boundary is `Makefile.in`; the script treats specific rule fragments there as the observable API of Automake generation.
- `config.status` output generation is part of the coverage, tying Automake file lists to Autoconf substitution and header regeneration behavior.

## Risks
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.
- Path-sensitive assertions make the coverage vulnerable to platform path conventions, VPATH differences, and timestamp ordering issues.

## Test/Build Signals
- The script executes `configure`, so it validates generated Autoconf/Automake integration rather than only static `Makefile.in` text.
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- `make distcheck` is used, which is a stronger packaging/installability signal than a plain build.
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `test ! -f @srcdir@/test.$(OBJEXT)`; `test -f test.$(OBJEXT)`; `test ! -f @srcdir@/m/o/r/e/test.$(OBJEXT)`; `test -f m/o/r/e/test.$(OBJEXT)`; `test ! -f @srcdir@/bar.$(OBJEXT)`.
