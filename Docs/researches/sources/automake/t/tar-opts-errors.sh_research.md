# Research: sources/automake/t/tar-opts-errors.sh

## Purpose
This shell test exercises `tar-opts-errors.sh` by building a focused regression scenario around Check the tar options diagnostics. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `configure.ac`, `Makefile.am`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `aclocal`, `grep`, `test`, `rm`, `echo`.

## Integration Points
- Archive-related cases integrate with `make dist` rule generation, tar format selection, and Automake's `am__tar` plumbing.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`, file existence or numeric assertions via `test`.
- The test also probes build-system switches such as `AM_INIT_AUTOMAKE`, `AUTOMAKE_OPTIONS`.
