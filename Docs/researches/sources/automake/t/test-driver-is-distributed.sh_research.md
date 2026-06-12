# Research: sources/automake/t/test-driver-is-distributed.sh

## Purpose
This shell test exercises `test-driver-is-distributed.sh` by building a focused regression scenario around Check regression of parallel-tests: - 'test-driver' script not correctly distributed when TESTS is defined in a subdir Makefile. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it iterates over variant flags or generated fixture combinations to cover multiple parser paths; then it validates stdout, log files, counts, and file-system side effects with shell assertions.
- The flow also includes a distribution pass to prove that the same metadata works after packaging and in out-of-tree rebuilds.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `mkdir`, `ls`, `test`, `echo`, `chmod`, `aclocal`, `automake`, `./configure`, `mv`, `diff`.

## Integration Points
- Custom test-driver cases bind Makefile variables such as `TEST_LOG_DRIVER`, `TEST_EXTENSIONS`, and `XFAIL_TESTS` to Automake's per-test execution templates.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.
- Permission-based checks assume Unix file mode semantics and may be less portable on restricted or non-POSIX environments.
- Distribution and archive tests are sensitive to helper tool availability and to Automake's generated rule names, which makes them higher-maintenance than simple compile checks.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE -a`; `./configure`; `$AUTOMAKE`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`, golden-file comparisons via `diff`.
- The test also probes build-system switches such as `TESTS`, `AM_INIT_AUTOMAKE`, `EXTRA_DIST`.
