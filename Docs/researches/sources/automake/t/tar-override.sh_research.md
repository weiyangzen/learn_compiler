# Research: sources/automake/t/tar-override.sh

## Purpose
This shell test exercises `tar-override.sh` by building a focused regression scenario around Check that the user can override the tar program used by "make dist" at runtime, by redefining the 'TAR' environment variable. Currently this works only when the tar format used is 'v7'; as of 2025 (automake-1.18), this is no longer the default, so force that format in our test setup. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Key shell variables: `TAR` drive fixture selection, harness flags, or expected outcome modes.
- Local shell helpers: `clean_temp()` package repeated setup, recheck, or assertion logic inside the script.
- Fixture artifacts are created in-place, including `configure.ac`, `am--tar`, `Makefile.am`, `am--tar-has-run`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it uses local helper functions to collapse repeated recheck or assertion sequences; then it runs generated make targets directly to trigger the behavior under test; then it validates stdout, log files, counts, and file-system side effects with shell assertions.
- The flow also includes a distribution pass to prove that the same metadata works after packaging and in out-of-tree rebuilds.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `echo`, `chmod`, `ls`, `test`, `aclocal`, `automake`, `./configure`.

## Integration Points
- Archive-related cases integrate with `make dist` rule generation, tar format selection, and Automake's `am__tar` plumbing.

## Risks
- Permission-based checks assume Unix file mode semantics and may be less portable on restricted or non-POSIX environments.
- Distribution and archive tests are sensitive to helper tool availability and to Automake's generated rule names, which makes them higher-maintenance than simple compile checks.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE`; `./configure`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`, file existence or numeric assertions via `test`.
- The test also probes build-system switches such as `AM_INIT_AUTOMAKE`.
