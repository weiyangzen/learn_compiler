# Research: sources/automake/t/test-log.sh

## Purpose
This shell test exercises `test-log.sh` by building a focused regression scenario around Check parallel-tests features: - log file creation - log file removal - stdout and stderr of a test script go in its log file - TEST_SUITE_LOG redefinition, at either automake or make time - VERBOSE environment variable support Keep in sync with 'tap-log.sh'. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Local shell helpers: `have_rst_section()` package repeated setup, recheck, or assertion logic inside the script.
- Fixture artifacts are created in-place, including `Makefile.am`, `pass.test`, `skip.test`, `xfail.test`, `fail.test`, `xpass.test`, `error.test`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it iterates over variant flags or generated fixture combinations to cover multiple parser paths; then it uses local helper functions to collapse repeated recheck or assertion sequences; then it invokes `run_make` for `check`, `recheck`, install/uninstall, or format-specific build targets; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `echo`, `chmod`, `aclocal`, `automake`, `./configure`, `run_make`, `ls`, `test`, `sed`, and additional standard shell tools.

## Integration Points
- The main integration point is the generated Automake project skeleton created in the temporary directory and then exercised through standard make targets.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.
- Timestamp-sensitive phases can be flaky on slow or coarse-grained file systems because rerun decisions depend on mtime ordering.
- Permission-based checks assume Unix file mode semantics and may be less portable on restricted or non-POSIX environments.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE -a`; `./configure`; `run_make -e FAIL TEST_SUITE_LOG=my.log check`; plus additional build invocations.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`, golden-file comparisons via `diff`, file existence or numeric assertions via `test`.
- The test also probes build-system switches such as `TESTS`, `TEST_SUITE_LOG`, `XFAIL_TESTS`, `FAIL`.
