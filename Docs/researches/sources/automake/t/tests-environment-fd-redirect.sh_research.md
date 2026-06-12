# Research: sources/automake/t/tests-environment-fd-redirect.sh

## Purpose
This shell test exercises `tests-environment-fd-redirect.sh` by building a focused regression scenario around Test for a behavior of 'TESTS_ENVIRONMENT' and 'AM_TESTS_ENVIRONMENT' w.r.t. file descriptor redirections which, although undocumented, is nonetheless required by Gnulib's 'tests/init.sh' and by coreutils' testsuite. The checked behavior is that we can portably do file descriptor redirections by placing them at the end of a {AM_,}TESTS_ENVIRONMENT definition without a following semicolon.  The need to support this is motivated in detail by coreutils bug#8846: <https://debbugs.gnu.org/cgi/bugreport.cgi?bug=8846> and the following CC:ed thread on bug-autoconf list: <https://lists.gnu.org/archive/html/bug-autoconf/2011-06/msg00002.html>. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `bar.test`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it iterates over variant flags or generated fixture combinations to cover multiple parser paths; then it invokes `run_make` for `check`, `recheck`, install/uninstall, or format-specific build targets; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `echo`, `chmod`, `aclocal`, `test`, `automake`, `run_make`, `grep`.

## Integration Points
- The main integration point is the generated Automake project skeleton created in the temporary directory and then exercised through standard make targets.

## Risks
- Permission-based checks assume Unix file mode semantics and may be less portable on restricted or non-POSIX environments.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE -a`; `run_make -O VERBOSE=y check`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`.
- The test also probes build-system switches such as `TESTS`.
