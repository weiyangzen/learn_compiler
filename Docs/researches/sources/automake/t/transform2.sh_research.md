# Research: sources/automake/t/transform2.sh

## Purpose
This shell test exercises `transform2.sh` by building a focused regression scenario around Make sure that --program-transform works even when multiple files are collapsed. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Local shell helpers: `main()` package repeated setup, recheck, or assertion logic inside the script.
- Fixture artifacts are created in-place, including `foo`, `bar.exe`, `s1.sh`, `s2.sh`, `m1.1`, `m2.1`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it uses local helper functions to collapse repeated recheck or assertion sequences; then it runs generated make targets directly to trigger the behavior under test; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `test`, `cp`, `aclocal`, `automake`, `./configure`, `echo`, `chmod`.

## Integration Points
- Transform cases integrate with Automake's filename transformation machinery and the target naming rules emitted into generated Makefiles.

## Risks
- Permission-based checks assume Unix file mode semantics and may be less portable on restricted or non-POSIX environments.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE`; `./configure --program-transform-name='s/[12]//' --prefix "$cwd/inst" --mandir "$cwd/inst/man"`; `./configure --program-transform-name='s/.*/foo/' --prefix "$cwd/inst" --mandir "$cwd/inst/man"`.
- Secondary verification signals include file existence or numeric assertions via `test`.
