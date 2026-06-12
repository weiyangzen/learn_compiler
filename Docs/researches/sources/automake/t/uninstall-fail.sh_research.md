# Research: sources/automake/t/uninstall-fail.sh

## Purpose
This shell test exercises `uninstall-fail.sh` by building a focused regression scenario around "make uninstall" complains and errors out on failures. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `Makefile.am`, `d/f`, `foobar.txt`, `$inst/share/foobar.txt`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it invokes `run_make` for `check`, `recheck`, install/uninstall, or format-specific build targets; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `mkdir`, `chmod`, `cat`, `test`, `aclocal`, `automake`, `./configure`, `run_make`, `grep`.

## Integration Points
- Uninstall cases integrate with generated install/uninstall targets and inspect how failures propagate from file-system operations back to make.

## Risks
- Permission-based checks assume Unix file mode semantics and may be less portable on restricted or non-POSIX environments.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE`; `./configure --prefix="$(pwd)/$inst"`; `run_make -M -e FAIL uninstall`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`, file existence or numeric assertions via `test`.
- The test also probes build-system switches such as `FAIL`.
