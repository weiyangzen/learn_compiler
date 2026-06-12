# Research: sources/automake/t/transform.sh

## Purpose
This shell test exercises `transform.sh` by building a focused regression scenario around Make sure that --program-transform works. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `h.sh`, `h.1`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `test`, `aclocal`, `automake`, `./configure`, `rm`.

## Integration Points
- Transform cases integrate with Automake's filename transformation machinery and the target naming rules emitted into generated Makefiles.

## Risks
- Most risk is maintenance risk: the script is short, but it hard-codes exact harness behavior and fixture names, so adjacent harness refactors can invalidate the expectations.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE`; `./configure --program-prefix=gnu- --prefix "$cwd/inst" --mandir "$cwd/inst/man"`.
- Secondary verification signals include file existence or numeric assertions via `test`.
