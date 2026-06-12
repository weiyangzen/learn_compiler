# Research: sources/automake/t/test-driver-custom.sh

## Purpose
This shell test exercises `test-driver-custom.sh` by building a focused regression scenario around Custom test drivers: per-extension test drivers. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Key shell variables: `VERBOSE` drive fixture selection, harness flags, or expected outcome modes.
- Fixture artifacts are created in-place, including `Makefile.am`, `wrapper.skel`, `1.chk`, `$log_file`, `1.exp`, `2.exp`, `3.exp`, `4.c.exp`, plus 3 more fixture paths; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it iterates over variant flags or generated fixture combinations to cover multiple parser paths; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `mkdir`, `echo`, `sed`, `chmod`, `rm`, `cp`, `aclocal`, `automake`, `./configure`, and additional standard shell tools.

## Integration Points
- The script integrates with Automake's TAP harness, especially how generated log drivers translate raw TAP streams into console progress lines, `.log` files, `.trs` metadata, and testsuite summaries.
- Custom test-driver cases bind Makefile variables such as `TEST_LOG_DRIVER`, `TEST_EXTENSIONS`, and `XFAIL_TESTS` to Automake's per-test execution templates.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.
- Permission-based checks assume Unix file mode semantics and may be less portable on restricted or non-POSIX environments.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE`; `./configure`.
- Secondary verification signals include golden-file comparisons via `diff`, file existence or numeric assertions via `test`.
- The test also probes build-system switches such as `TESTS`, `TEST_LOG_DRIVER`, `TEST_LOG_DRIVER_FLAGS`, `TEST_EXTENSIONS`.
