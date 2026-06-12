# Research: sources/automake/t/test-metadata-global-log.sh

## Purpose
This shell test exercises `test-metadata-global-log.sh` by building a focused regression scenario around Custom test drivers and parallel test harness: check the documented semantics for deciding when the content of a test log file should be copied in the global test-suite.log file.  Currently, this is done with the use of the reStructuredText field ':copy-in-global-log:' in the associated '.trs' files. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `Makefile.am`, `passthrough-driver`, `no-1.test`, `no-2.test`, `no-3.test`, `no-4.test`, `yes-1.test`, `yes-2.test`, plus 3 more fixture paths; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it iterates over variant flags or generated fixture combinations to cover multiple parser paths; then it runs generated make targets directly to trigger the behavior under test; then it validates stdout, log files, counts, and file-system side effects with shell assertions.
- A second execution phase exercises incremental behavior by removing logs, touching timestamps, or calling `recheck` so that only selected tests are rerun while previous results are still summarized.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `echo`, `chmod`, `aclocal`, `automake`, `./configure`, `grep`.

## Integration Points
- The script integrates with Automake's TAP harness, especially how generated log drivers translate raw TAP streams into console progress lines, `.log` files, `.trs` metadata, and testsuite summaries.
- Custom test-driver cases bind Makefile variables such as `TEST_LOG_DRIVER`, `TEST_EXTENSIONS`, and `XFAIL_TESTS` to Automake's per-test execution templates.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.
- Timestamp-sensitive phases can be flaky on slow or coarse-grained file systems because rerun decisions depend on mtime ordering.
- Permission-based checks assume Unix file mode semantics and may be less portable on restricted or non-POSIX environments.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE`; `./configure`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`.
- The test also probes build-system switches such as `TESTS`, `TEST_LOG_DRIVER`, `FAIL`.
