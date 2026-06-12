# Research: sources/automake/t/tar-ustar-id-too-high.sh

## Purpose
This shell test exercises `tar-ustar-id-too-high.sh` by building a focused regression scenario around Check that UID or GID too high for the ustar format are correctly recognized and diagnosed by configure.  See bug#8343 and bug#13588. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Local shell helpers: `run_configure()`, `checked()` package repeated setup, recheck, or assertion logic inside the script.
- Fixture artifacts are created in-place, including `configure.ac`, `bin/id`, `Makefile.am`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it uses local helper functions to collapse repeated recheck or assertion sequences; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `test`, `grep`, `aclocal`, `automake`, `mkdir`, `chmod`.

## Integration Points
- Archive-related cases integrate with `make dist` rule generation, tar format selection, and Automake's `am__tar` plumbing.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.
- Permission-based checks assume Unix file mode semantics and may be less portable on restricted or non-POSIX environments.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`.
- The test also probes build-system switches such as `AM_INIT_AUTOMAKE`.
