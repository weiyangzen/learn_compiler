# Research: sources/automake/t/tap-more2.sh

## Purpose
tap-more2.sh is a focused Automake regression test. The script relies on `tap-setup.sh` or `fetch_tap_driver` to exercise Automake's TAP driver, log collation, result mapping, and parser edge cases. It stages Autoconf inputs using macros such as `AC_PROG_CC`, `AC_OUTPUT`. On the Automake side it manipulates variables/rules including `LOG_COMPILER`, `TESTS`, `EXTRA_DIST`, `check_SCRIPTS`, `check_PROGRAMS`, `foo_test_SOURCES`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_PROG_CC`, `AC_OUTPUT`.
- Important Automake variables or rule knobs: `LOG_COMPILER`, `TESTS`, `EXTRA_DIST`, `check_SCRIPTS`, `check_PROGRAMS`, `foo_test_SOURCES`.
- `count_test_results` is the result-accounting oracle for PASS/FAIL/XFAIL/XPASS/SKIP/ERROR totals.
- `run_make` executes the generated testsuite while capturing normalized stdout/stderr for later assertions.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- It fetches the TAP driver explicitly, then writes a custom `Makefile.am`/test set around that driver.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- After generating templates, the script runs `configure` to materialize output files and to verify that generated rules survive an actual configuration pass.
- A final execution phase invokes `make` or `run_make` and inspects resulting logs, summaries, built files, or cleanup effects.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- `fetch_tap_driver` is required to stage the TAP log driver script used by the test project.
- Core external tools exercised here are `aclocal`, `autoconf`, `automake`, the generated `configure` script.
- Compiler or language probes are part of the fixture, so the scenario depends on the corresponding Autoconf language support being available.

## Integration Points
- Autoconf integration is driven through `AC_PROG_CC`, `AC_OUTPUT`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `LOG_COMPILER`, `TESTS`, `EXTRA_DIST`, `check_SCRIPTS`, `check_PROGRAMS`, `foo_test_SOURCES`, all of which steer rule expansion in the staged `Makefile.am`.

## Risks
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.
- TAP expectations mix parser semantics with presentation rules; changes in logging or normalization can shift pass/error classifications unexpectedly.

## Test/Build Signals
- The script executes `configure`, so it validates generated Autoconf/Automake integration rather than only static `Makefile.in` text.
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- `make distcheck` is used, which is a stronger packaging/installability signal than a plain build.
- The script asserts normalized testsuite counters, so it checks summary accounting in addition to raw output.
- Representative assertions in this script include `run_make -O $target`; `count_test_results total=3 pass=1 fail=0 xpass=0 xfail=1 skip=1 error=0`.
