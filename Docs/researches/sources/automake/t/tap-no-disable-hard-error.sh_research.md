# Research: sources/automake/t/tap-no-disable-hard-error.sh

## Purpose
TAP support: - "Bail out!" magic and TAP parse errors are not disabled nor turned into simple failures by the definition DISABLE_HARD_ERRORS. The script relies on `tap-setup.sh` or `fetch_tap_driver` to exercise Automake's TAP driver, log collation, result mapping, and parser edge cases. On the Automake side it manipulates variables/rules including `TEST_LOG_COMPILER`, `TESTS`.

## Important APIs/Data Structures
- Important Automake variables or rule knobs: `TEST_LOG_COMPILER`, `TESTS`.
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

## Integration Points
- Automake integration points include `TEST_LOG_COMPILER`, `TESTS`, all of which steer rule expansion in the staged `Makefile.am`.

## Risks
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.
- TAP expectations mix parser semantics with presentation rules; changes in logging or normalization can shift pass/error classifications unexpectedly.

## Test/Build Signals
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- The script asserts normalized testsuite counters, so it checks summary accounting in addition to raw output.
- Representative assertions in this script include `run_make -O -e FAIL check`; `count_test_results total=3 pass=0 fail=0 xpass=0 xfail=0 skip=0 error=3`.
