# Research: sources/automake/t/test-driver-custom-multitest-recheck2.sh

## Purpose
This shell test exercises `test-driver-custom-multitest-recheck2.sh` by building a focused regression scenario around Custom test drivers: try the "recheck" functionality with test protocols that allow multiple testcases in a single test script.  In particular, check that this still works when we override $(TESTS) and $(TEST_LOGS) at make runtime. See also related tests 'test-driver-custom-multitest-recheck.sh' and 'parallel-tests-recheck-override.sh'. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `Makefile.am`, `a.test`, `b.test`, `c.test`, `a.run`, `b.run`, `c.run`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.
- `count_test_results` is the main result-summary API: the script compares aggregated PASS/FAIL/XFAIL/SKIP/ERROR counts against an expected distribution.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it iterates over variant flags or generated fixture combinations to cover multiple parser paths; then it invokes `run_make` for `check`, `recheck`, install/uninstall, or format-specific build targets; then it validates stdout, log files, counts, and file-system side effects with shell assertions.
- A second execution phase exercises incremental behavior by removing logs, touching timestamps, or calling `recheck` so that only selected tests are rerun while previous results are still summarized.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cp`, `cat`, `echo`, `chmod`, `aclocal`, `automake`, `mkdir`, `$srcdir/configure`, `run_make`, `test`, and additional standard shell tools.

## Integration Points
- The script integrates with Automake's TAP harness, especially how generated log drivers translate raw TAP streams into console progress lines, `.log` files, `.trs` metadata, and testsuite summaries.
- Custom test-driver cases bind Makefile variables such as `TEST_LOG_DRIVER`, `TEST_EXTENSIONS`, and `XFAIL_TESTS` to Automake's per-test execution templates.

## Risks
- Timestamp-sensitive phases can be flaky on slow or coarse-grained file systems because rerun decisions depend on mtime ordering.
- Permission-based checks assume Unix file mode semantics and may be less portable on restricted or non-POSIX environments.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE`; `$srcdir/configure`; `run_make -O -e FAIL check`; plus additional build invocations.
- Expected aggregate result distributions are asserted with `count_test_results`, including `total=5 pass=2 fail=1 xpass=1 xfail=0 skip=1 error=0`; `total=0 pass=0 fail=0 xpass=0 xfail=0 skip=0 error=0`; `total=0 pass=0 fail=0 xpass=0 xfail=0 skip=0 error=0`; and later rerun counts.
- The test also probes build-system switches such as `TESTS`, `TEST_LOG_DRIVER`, `FAIL`.
