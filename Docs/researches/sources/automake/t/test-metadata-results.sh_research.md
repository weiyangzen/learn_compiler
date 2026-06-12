# Research: sources/automake/t/test-metadata-results.sh

## Purpose
This shell test exercises `test-metadata-results.sh` by building a focused regression scenario around Parallel testsuite harness: check APIs for the registering of test results in '*.trs' files, as documented in the automake manual. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Local shell helpers: `mk_check()`, `count_test_results()` package repeated setup, recheck, or assertion logic inside the script.
- Fixture artifacts are created in-place, including `Makefile.am`, `dummy-driver`, `foo.test`, `bar.test`, `$log_file`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.
- `count_test_results` is the main result-summary API: the script compares aggregated PASS/FAIL/XFAIL/SKIP/ERROR counts against an expected distribution.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it iterates over variant flags or generated fixture combinations to cover multiple parser paths; then it uses local helper functions to collapse repeated recheck or assertion sequences; then it invokes `run_make` for `check`, `recheck`, install/uninstall, or format-specific build targets; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `cp`, `chmod`, `run_make`, `grep`, `test`, `count_test_results`, `aclocal`, `automake`, `./configure`, and additional standard shell tools.

## Integration Points
- The script integrates with Automake's TAP harness, especially how generated log drivers translate raw TAP streams into console progress lines, `.log` files, `.trs` metadata, and testsuite summaries.
- Custom test-driver cases bind Makefile variables such as `TEST_LOG_DRIVER`, `TEST_EXTENSIONS`, and `XFAIL_TESTS` to Automake's per-test execution templates.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.
- Permission-based checks assume Unix file mode semantics and may be less portable on restricted or non-POSIX environments.

## Test/Build Signals
- Primary execution signals come from: `run_make -O -e $stat -- check`; `$ACLOCAL`; `$AUTOMAKE`; `./configure`.
- Expected aggregate result distributions are asserted with `count_test_results`, including `()`; `total=0 pass=0 fail=0 xpass=0 xfail=0 skip=0 error=0`; `total=2 pass=0 fail=1 xpass=0 xfail=0 skip=1 error=0`; and later rerun counts.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`.
- The test also probes build-system switches such as `TESTS`, `TEST_LOG_DRIVER`, `FAIL`.
