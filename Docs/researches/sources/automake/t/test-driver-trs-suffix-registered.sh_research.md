# Research: sources/automake/t/test-driver-trs-suffix-registered.sh

## Purpose
This shell test exercises `test-driver-trs-suffix-registered.sh` by building a focused regression scenario around parallel-tests support: the following are registered with '.SUFFIXES': - .log - .trs (used by files that store test results and metadata) - .test if $(TEST_EXTENSIONS) is not defined - stuff in $(TEST_EXTENSIONS) otherwise. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `1.am`, `2.am`, `Makefile.am`, `test-driver`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it iterates over variant flags or generated fixture combinations to cover multiple parser paths; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `aclocal`, `automake`, `sed`, `grep`.

## Integration Points
- Custom test-driver cases bind Makefile variables such as `TEST_LOG_DRIVER`, `TEST_EXTENSIONS`, and `XFAIL_TESTS` to Automake's per-test execution templates.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE 1`; `$AUTOMAKE 2`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`.
- The test also probes build-system switches such as `TESTS`, `TEST_EXTENSIONS`.
