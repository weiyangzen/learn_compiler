# Research: sources/automake/t/tap-merge-stdout-stderr.sh

## Purpose
TAP support: - The Automake TAP driver has an option that instruct it to read TAP input also from the stderr of the test command, not only its stdout. The script relies on `tap-setup.sh` or `fetch_tap_driver` to exercise Automake's TAP driver, log collation, result mapping, and parser edge cases. It stages Autoconf inputs using macros such as `AM_TEST_LOG_DRIVER_FLAGS`. On the Automake side it manipulates variables/rules including `TESTS`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AM_TEST_LOG_DRIVER_FLAGS`.
- Important Automake variables or rule knobs: `TESTS`.
- `count_test_results` is the result-accounting oracle for PASS/FAIL/XFAIL/XPASS/SKIP/ERROR totals.
- `run_make` executes the generated testsuite while capturing normalized stdout/stderr for later assertions.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- It then imports `tap-setup.sh`, so the test inherits a prebuilt TAP-oriented project skeleton before specializing the individual `.test` payloads.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- A final execution phase invokes `make` or `run_make` and inspects resulting logs, summaries, built files, or cleanup effects.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- `tap-setup.sh` seeds TAP-aware test rules, expected log layout, and helper conventions for TAP driver coverage.
- `fetch_tap_driver` is required to stage the TAP log driver script used by the test project.

## Integration Points
- Autoconf integration is driven through `AM_TEST_LOG_DRIVER_FLAGS`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `TESTS`, all of which steer rule expansion in the staged `Makefile.am`.

## Risks
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.
- TAP expectations mix parser semantics with presentation rules; changes in logging or normalization can shift pass/error classifications unexpectedly.

## Test/Build Signals
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- The script asserts normalized testsuite counters, so it checks summary accounting in addition to raw output.
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `run_make -O check`; `count_test_results total=4 pass=2 fail=0 xpass=0 xfail=1 skip=1 error=0`; `grep '^# all\.test: foo foo foo' stdout`; `run_make -O -e FAIL check`; `count_test_results total=2 pass=1 fail=0 xpass=0 xfail=0 skip=0 error=1`.
