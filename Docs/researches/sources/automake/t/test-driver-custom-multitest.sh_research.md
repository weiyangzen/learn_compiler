# Research: sources/automake/t/test-driver-custom-multitest.sh

## Purpose
This shell test exercises `test-driver-custom-multitest.sh` by building a focused regression scenario around Custom test drivers: check that we can easily support test protocols that allow multiple testcases in a single test script.  This test not only checks implementation details in Automake's custom test drivers support, but also serves as a "usability test" for our APIs. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `Makefile.am`, `pass.t`, `fail.t`, `fail2.t`, `pass-fail.t`, `pass4-skip.t`, `pass3-skip2-xfail.t`, `pass-xpass-fail-xfail-skip-error.t`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.
- `count_test_results` is the main result-summary API: the script compares aggregated PASS/FAIL/XFAIL/SKIP/ERROR counts against an expected distribution.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it iterates over variant flags or generated fixture combinations to cover multiple parser paths; then it invokes `run_make` for `check`, `recheck`, install/uninstall, or format-specific build targets; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cp`, `cat`, `echo`, `mv`, `chmod`, `aclocal`, `automake`, `mkdir`, `$srcdir/configure`, `run_make`, and additional standard shell tools.

## Integration Points
- Custom test-driver cases bind Makefile variables such as `TEST_LOG_DRIVER`, `TEST_EXTENSIONS`, and `XFAIL_TESTS` to Automake's per-test execution templates.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.
- Permission-based checks assume Unix file mode semantics and may be less portable on restricted or non-POSIX environments.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE`; `$srcdir/configure`; `run_make -O -e FAIL check || { cat test-suite.log; exit 1; }`; plus additional build invocations.
- Expected aggregate result distributions are asserted with `count_test_results`, including `total=23 pass=10 fail=5 skip=4 xfail=2 xpass=1 error=1`; `total=7 pass=4 fail=0 skip=2 xfail=1 xpass=0 error=0`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`.
- The test also probes build-system switches such as `TESTS`, `TEST_EXTENSIONS`, `FAIL`.
