# Research: sources/automake/t/tap-fancy.sh

## Purpose
TAP support: some unusual forms for valid TAP input. See also related test 'tap-fancy2.sh'. The script relies on `tap-setup.sh` or `fetch_tap_driver` to exercise Automake's TAP driver, log collation, result mapping, and parser edge cases.

## Important APIs/Data Structures
- `count_test_results` is the result-accounting oracle for PASS/FAIL/XFAIL/XPASS/SKIP/ERROR totals.
- `run_make` executes the generated testsuite while capturing normalized stdout/stderr for later assertions.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- It then imports `tap-setup.sh`, so the test inherits a prebuilt TAP-oriented project skeleton before specializing the individual `.test` payloads.
- A final execution phase invokes `make` or `run_make` and inspects resulting logs, summaries, built files, or cleanup effects.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- `tap-setup.sh` seeds TAP-aware test rules, expected log layout, and helper conventions for TAP driver coverage.

## Integration Points

## Risks
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.
- TAP expectations mix parser semantics with presentation rules; changes in logging or normalization can shift pass/error classifications unexpectedly.

## Test/Build Signals
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- The script asserts normalized testsuite counters, so it checks summary accounting in addition to raw output.
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `run_make -O -e FAIL check`; `count_test_results total=21 pass=6 fail=6 xfail=4 xpass=1 skip=4 error=0`; `run_make -O -e FAIL check`; `count_test_results total=6 pass=1 fail=1 xfail=1 xpass=1 skip=1 error=1`; `$FGREP "PASS: all.test 1 $weirdchars" stdout`.
