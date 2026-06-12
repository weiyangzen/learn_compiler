# Research: sources/automake/t/vala-libs-distcheck.sh

## Purpose
This shell test exercises `vala-libs-distcheck.sh` by building a focused regression scenario around Building libraries (libtool and static) from Vala sources. And use of vapi files to call C code from Vala. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Key shell variables: `SUBDIRS` drive fixture selection, harness flags, or expected outcome modes.
- Fixture artifacts are created in-place, including `Makefile.am`, `data/atest.pc.in`, `data/Makefile.am`, `src/atest.deps.in`, `src/atest.vala`, `src/Makefile.am`, `src/cservice.c`, `src/cservice.h`, plus 1 more fixture paths; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it validates stdout, log files, counts, and file-system side effects with shell assertions.
- The flow also includes a distribution pass to prove that the same metadata works after packaging and in out-of-tree rebuilds.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `mkdir`, `cp`, `aclocal`, `automake`, `./configure`, `test`.
- Vala-oriented cases depend on `valac` discovery or on stub compiler scripts placed earlier in `PATH`.

## Integration Points
- Vala cases integrate Automake language support with compiler detection, generated headers/vapi files, and distribution checks across nested Makefiles.

## Risks
- Distribution and archive tests are sensitive to helper tool availability and to Automake's generated rule names, which makes them higher-maintenance than simple compile checks.
- Toolchain-oriented fixtures rely on stubbed or discovered external tools; environment drift can change whether the test exercises the intended branch.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE -a`; `./configure`.
- Secondary verification signals include file existence or numeric assertions via `test`.
- The test also probes build-system switches such as `AM_INIT_AUTOMAKE`, `EXTRA_DIST`, `VALAC`, `VALAFLAGS`.
