# Research: sources/automake/t/testsuite-summary-reference-log.sh

## Purpose
This shell test exercises `testsuite-summary-reference-log.sh` by building a focused regression scenario around Check that the global testsuite log file referenced in the testsuite summary and in the global testsuite log itself is correct. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `fail`, `Makefile.am`, `sub/Makefile.am`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it invokes `run_make` for `check`, `recheck`, install/uninstall, or format-specific build targets; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `mv`, `cat`, `chmod`, `aclocal`, `automake`, `mkdir`, `../configure`, `run_make`, `grep`, `echo`, and additional standard shell tools.

## Integration Points
- The main integration point is the generated Automake project skeleton created in the temporary directory and then exercised through standard make targets.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.
- Permission-based checks assume Unix file mode semantics and may be less portable on restricted or non-POSIX environments.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE -a`; `run_make -O -e FAIL check`; `run_make -O -e FAIL TEST_SUITE_LOG=bar/bar.log check`; plus additional build invocations.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`.
- The test also probes build-system switches such as `TESTS`, `TEST_SUITE_LOG`, `FAIL`.
