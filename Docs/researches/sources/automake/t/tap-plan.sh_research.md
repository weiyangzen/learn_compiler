# Research: sources/automake/t/tap-plan.sh

## Purpose
This shell test exercises `tap-plan.sh` by building a focused regression scenario around TAP support: - test scripts with the test plan at the beginning - test scripts with the test plan at the end. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh`, `tap-setup.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `top.test`, `bot.test`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.
- `count_test_results` is the main result-summary API: the script compares aggregated PASS/FAIL/XFAIL/SKIP/ERROR counts against an expected distribution.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it iterates over variant flags or generated fixture combinations to cover multiple parser paths; then it invokes `run_make` for `check`, `recheck`, install/uninstall, or format-specific build targets; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh`, `tap-setup.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `run_make`, `count_test_results`.

## Integration Points
- The script integrates with Automake's TAP harness, especially how generated log drivers translate raw TAP streams into console progress lines, `.log` files, `.trs` metadata, and testsuite summaries.
- Custom test-driver cases bind Makefile variables such as `TEST_LOG_DRIVER`, `TEST_EXTENSIONS`, and `XFAIL_TESTS` to Automake's per-test execution templates.

## Risks
- Most risk is maintenance risk: the script is short, but it hard-codes exact harness behavior and fixture names, so adjacent harness refactors can invalidate the expectations.

## Test/Build Signals
- Primary execution signals come from: `run_make -O check TESTS='top.test bot.test' TEST_LOG_DRIVER_FLAGS="$tap_flags"`.
- Expected aggregate result distributions are asserted with `count_test_results`, including `total=7 pass=5 xfail=1 skip=1 fail=0 xpass=0 error=0`.
- The test also probes build-system switches such as `TESTS`, `TEST_LOG_DRIVER`, `TEST_LOG_DRIVER_FLAGS`.
