# Research: sources/automake/t/test-trs-recover2.sh

## Purpose
This shell test exercises `test-trs-recover2.sh` by building a focused regression scenario around Also test that have only run before should be counted in the final testsuite summary. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Key shell variables: `TEST_STATUS` drive fixture selection, harness flags, or expected outcome modes.
- Fixture artifacts are created in-place, including `Makefile.am`, `foo.test`, `bar.test`, `t`, `baz.test`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it invokes `run_make` for `check`, `recheck`, install/uninstall, or format-specific build targets; then it validates stdout, log files, counts, and file-system side effects with shell assertions.
- A second execution phase exercises incremental behavior by removing logs, touching timestamps, or calling `recheck` so that only selected tests are rerun while previous results are still summarized.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `aclocal`, `automake`, `./configure`, `chmod`, `rm`, `test`, `run_make`, `grep`, `sed`, and additional standard shell tools.

## Integration Points
- The main integration point is the generated Automake project skeleton created in the temporary directory and then exercised through standard make targets.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.
- Timestamp-sensitive phases can be flaky on slow or coarse-grained file systems because rerun decisions depend on mtime ordering.
- Permission-based checks assume Unix file mode semantics and may be less portable on restricted or non-POSIX environments.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE -a`; `./configure`; `run_make -O recheck`; plus additional build invocations.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`, golden-file comparisons via `diff`, file existence or numeric assertions via `test`.
- The test also probes build-system switches such as `TESTS`, `RECHECK_LOGS`.
