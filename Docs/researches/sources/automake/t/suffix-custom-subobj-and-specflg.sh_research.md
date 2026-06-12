# Research: sources/automake/t/suffix-custom-subobj-and-specflg.sh

## Purpose
Tests that Automake understands suffix rules with renamed objects and subdir objects. Reported by Florian Briegel. The script probes custom suffix transformations, object renaming, or suffix-driven source discovery in generated make rules. It stages Autoconf inputs using macros such as `AC_PROG_CC`, `AC_OUTPUT`. On the Automake side it manipulates variables/rules including `AUTOMAKE_OPTIONS`, `SUFFIXES`, `DISTCLEANFILES`, `bin_PROGRAMS`, `foo_SOURCES`, `foo_CFLAGS`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_PROG_CC`, `AC_OUTPUT`.
- Important Automake variables or rule knobs: `AUTOMAKE_OPTIONS`, `SUFFIXES`, `DISTCLEANFILES`, `bin_PROGRAMS`, `foo_SOURCES`, `foo_CFLAGS`.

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

## Integration Points
- Autoconf integration is driven through `AC_PROG_CC`, `AC_OUTPUT`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `AUTOMAKE_OPTIONS`, `SUFFIXES`, `DISTCLEANFILES`, `bin_PROGRAMS`, `foo_SOURCES`, `foo_CFLAGS`, all of which steer rule expansion in the staged `Makefile.am`.

## Risks
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.
- Path-sensitive assertions make the coverage vulnerable to platform path conventions, VPATH differences, and timestamp ordering issues.
- The scenario relies on external tool behavior such as `strip`, compiler suffix handling, or make suffix rules, which may vary by environment.

## Test/Build Signals
- The script executes `configure`, so it validates generated Autoconf/Automake integration rather than only static `Makefile.in` text.
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- `make distcheck` is used, which is a stronger packaging/installability signal than a plain build.
- Success is signaled by the scripted command sequence completing without tripping the harness failure helpers.
