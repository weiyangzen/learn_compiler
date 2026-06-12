# Research: sources/automake/t/transform3.sh

## Purpose
This shell test exercises `transform3.sh` by building a focused regression scenario around Make sure that --program-transform does not transform too much stuff (in particular, pgklibdir, pkgdatadir and pkglibexecdir). It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `configure.ac`, `Makefile.am`, `libzap.c`, `foo`, `bar.txt`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `find`, `test`, `echo`, `cp`, `chmod`, `aclocal`, `automake`, `./configure`, `rm`.

## Integration Points
- Transform cases integrate with Automake's filename transformation machinery and the target naming rules emitted into generated Makefiles.

## Risks
- Permission-based checks assume Unix file mode semantics and may be less portable on restricted or non-POSIX environments.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE -a`; `./configure --program-prefix=gnu- --prefix "$(pwd)/inst"`.
- Secondary verification signals include file existence or numeric assertions via `test`.
- The test also probes build-system switches such as `AM_INIT_AUTOMAKE`.
