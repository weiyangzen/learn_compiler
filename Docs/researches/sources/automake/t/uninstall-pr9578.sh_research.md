# Research: sources/automake/t/uninstall-pr9578.sh

## Purpose
This shell test exercises `uninstall-pr9578.sh` by building a focused regression scenario around Check against automake bug#9578: "make uninstall" issued before "make install" or after a mere "make install-data" or a mere "make install-exec" failed spuriously. FIXME: this test only deal with DATA and script primaries; maybe we need sister tests for other primaries too?  E.g., PROGRAMS, LISP, PYTHON, etc. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `Makefile.am`, `foo`, `bar`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it runs generated make targets directly to trigger the behavior under test; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `aclocal`, `automake`, `./configure`, `test`, `rm`.

## Integration Points
- Uninstall cases integrate with generated install/uninstall targets and inspect how failures propagate from file-system operations back to make.

## Risks
- Most risk is maintenance risk: the script is short, but it hard-codes exact harness behavior and fixture names, so adjacent harness refactors can invalidate the expectations.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE`; `./configure --prefix="$(pwd)/inst"`.
- Secondary verification signals include file existence or numeric assertions via `test`.
