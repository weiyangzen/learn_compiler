# Research: sources/automake/t/tap-plan-errors.sh

## Purpose
TAP support: the following situations should be flagged as errors: - unmatched test plan (too few tests run) - multiple test plans - missing test plan - misplaced test plan (tests run after a late plan) Checks about unplanned tests are performed in 'tap-unplanned.sh' and 'tap-skip-whole-badcount.sh'.  More checks about corner-cases in TAP plans are performed in 'tap-plan-corner.sh'. The script relies on `tap-setup.sh` or `fetch_tap_driver` to exercise Automake's TAP driver, log collation, result mapping, and parser edge cases.

## Important APIs/Data Structures
- Local shell helpers: `my_check()`.
- `count_test_results` is the result-accounting oracle for PASS/FAIL/XFAIL/XPASS/SKIP/ERROR totals.
- `run_make` executes the generated testsuite while capturing normalized stdout/stderr for later assertions.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- It then imports `tap-setup.sh`, so the test inherits a prebuilt TAP-oriented project skeleton before specializing the individual `.test` payloads.
- Local helper functions (`my_check`) encapsulate repeated assertions or fixture generation before the main scenario executes.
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
- Representative assertions in this script include `test -n "$err" || fatal_ "\$err not set before calling my_check"`; `run_make -O -e FAIL check`; `count_test_results "$@"`; `grep "^ERROR: all\\.test $err$" stdout`.
