# Research: sources/automake/t/test-driver-strip-vpath.sh

## Purpose
This shell test exercises `test-driver-strip-vpath.sh` by building a focused regression scenario around Custom test drivers: check that the test name passed to the test driver has any VPATH prefix stripped. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `Makefile.am`, `checkstrip-driver`, `$log_file`, `$trs_file`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it runs generated make targets directly to trigger the behavior under test; then it validates stdout, log files, counts, and file-system side effects with shell assertions.
- The flow also includes a distribution pass to prove that the same metadata works after packaging and in out-of-tree rebuilds.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `mkdir`, `mv`, `rm`, `cat`, `echo`, `chmod`, `aclocal`, `automake`, `../src/configure`, `"$ocwd"/src/configure`, and additional standard shell tools.

## Integration Points
- The script integrates with Automake's TAP harness, especially how generated log drivers translate raw TAP streams into console progress lines, `.log` files, `.trs` metadata, and testsuite summaries.
- Custom test-driver cases bind Makefile variables such as `TEST_LOG_DRIVER`, `TEST_EXTENSIONS`, and `XFAIL_TESTS` to Automake's per-test execution templates.

## Risks
- Permission-based checks assume Unix file mode semantics and may be less portable on restricted or non-POSIX environments.
- Distribution and archive tests are sensitive to helper tool availability and to Automake's generated rule names, which makes them higher-maintenance than simple compile checks.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE`; `./configure`.
- The test also probes build-system switches such as `TESTS`, `TEST_LOG_DRIVER`, `EXTRA_DIST`.
