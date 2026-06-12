# Research: sources/automake/t/subobj9.sh

## Purpose
Test for PR 312. The script targets `subdir-objects` behavior, renamed object paths, cleanup rules, or VPATH interactions for sources below subdirectories. It stages Autoconf inputs using macros such as `AC_INIT`, `AM_INIT_AUTOMAKE`, `AC_PROG_CXX`, `AM_PROG_AR`, `AM_PROG_LIBTOOL`. On the Automake side it manipulates variables/rules including `libfoo_la_SOURCES`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_INIT`, `AM_INIT_AUTOMAKE`, `AC_PROG_CXX`, `AM_PROG_AR`, `AM_PROG_LIBTOOL`, `AC_CONFIG_FILES`, `AC_OUTPUT`.
- Important Automake variables or rule knobs: `libfoo_la_SOURCES`.
- `run_make` executes the generated testsuite while capturing normalized stdout/stderr for later assertions.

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
- Autoconf integration is driven through `AC_INIT`, `AM_INIT_AUTOMAKE`, `AC_PROG_CXX`, `AM_PROG_AR`, `AM_PROG_LIBTOOL`, `AC_CONFIG_FILES`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `libfoo_la_SOURCES`, all of which steer rule expansion in the staged `Makefile.am`.
- `config.status` output generation is part of the coverage, tying Automake file lists to Autoconf substitution and header regeneration behavior.

## Risks
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.
- Path-sensitive assertions make the coverage vulnerable to platform path conventions, VPATH differences, and timestamp ordering issues.

## Test/Build Signals
- The script executes `configure`, so it validates generated Autoconf/Automake integration rather than only static `Makefile.in` text.
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- `make distcheck` is used, which is a stronger packaging/installability signal than a plain build.
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `run_make -O print`; `grep 'BEG1: .*--tag=CXX.*--mode=compile.* :1END' stdout`; `grep 'BEG2: .*--tag=CXX.*--mode=link.* :2END' stdout`; `run_make -M distcheck`; `grep 'overriding commands' output && exit 1`.
