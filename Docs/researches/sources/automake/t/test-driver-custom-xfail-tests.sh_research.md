# Research: sources/automake/t/test-driver-custom-xfail-tests.sh

## Purpose
This shell test exercises `test-driver-custom-xfail-tests.sh` by building a focused regression scenario around Custom test drivers: "abstract" XFAIL_TESTS support. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `Makefile.am`, `sub1/Makefile.am`, `sub2/Makefile.am`, `pass.test`, `xfail.test`, `td`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.
- `count_test_results` is the main result-summary API: the script compares aggregated PASS/FAIL/XFAIL/SKIP/ERROR counts against an expected distribution.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it iterates over variant flags or generated fixture combinations to cover multiple parser paths; then it invokes `run_make` for `check`, `recheck`, install/uninstall, or format-specific build targets; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `mkdir`, `chmod`, `cp`, `echo`, `aclocal`, `automake`, `./configure`, `run_make`, `test`, and additional standard shell tools.

## Integration Points
- The script integrates with Automake's TAP harness, especially how generated log drivers translate raw TAP streams into console progress lines, `.log` files, `.trs` metadata, and testsuite summaries.
- Custom test-driver cases bind Makefile variables such as `TEST_LOG_DRIVER`, `TEST_EXTENSIONS`, and `XFAIL_TESTS` to Automake's per-test execution templates.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.
- Permission-based checks assume Unix file mode semantics and may be less portable on restricted or non-POSIX environments.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE`; `./configure`; `run_make -O check`; plus additional build invocations.
- Expected aggregate result distributions are asserted with `count_test_results`, including `total=7 pass=0 xpass=1 fail=1 xfail=5 skip=0 error=0`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`, file existence or numeric assertions via `test`.
- The test also probes build-system switches such as `TESTS`, `TEST_LOG_DRIVER`, `XFAIL_TESTS`, `FAIL`, `AUTOMAKE_OPTIONS`.
