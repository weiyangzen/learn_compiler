# Research: sources/automake/t/subdir-keep-going-pr12554.sh

## Purpose
Check that the Automake-generated recursive rules are resilient against false positives in deciding whether make is running with the '-k' option, and thus whether a failure into one of the $(SUBDIRS) should still prevent recursion in the following $(SUBDIRS) entries.  See automake bug#12544. The script focuses on `SUBDIRS`, recursive configure/make generation, ordering, conditional recursion, or cleaning behavior across nested directories. It stages Autoconf inputs using macros such as `AC_CONFIG_FILES`, `AC_OUTPUT`, `AM_MAKEFLAGS`. On the Automake side it manipulates variables/rules including `SUBDIRS`, `TESTS`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_CONFIG_FILES`, `AC_OUTPUT`, `AM_MAKEFLAGS`.
- Important Automake variables or rule knobs: `SUBDIRS`, `TESTS`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- After generating templates, the script runs `configure` to materialize output files and to verify that generated rules survive an actual configuration pass.
- A final execution phase invokes `make` or `run_make` and inspects resulting logs, summaries, built files, or cleanup effects.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.

## Integration Points
- Autoconf integration is driven through `AC_CONFIG_FILES`, `AC_OUTPUT`, `AM_MAKEFLAGS`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `SUBDIRS`, `TESTS`, all of which steer rule expansion in the staged `Makefile.am`.
- `config.status` output generation is part of the coverage, tying Automake file lists to Autoconf substitution and header regeneration behavior.

## Risks
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.
- Path-sensitive assertions make the coverage vulnerable to platform path conventions, VPATH differences, and timestamp ordering issues.

## Test/Build Signals
- The script executes `configure`, so it validates generated Autoconf/Automake integration rather than only static `Makefile.in` text.
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- Representative assertions in this script include `test -f ../sub1/ko`; `test $st -gt 0 || exit 1`; `test ! -r sub2/ok`.
