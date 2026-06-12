# Research: sources/automake/t/toplevelmd.sh

## Purpose
This shell test is a focused regression for `toplevelmd.sh`, targeting the `toplevelmd` behavior exposed through an Automake-generated build or test harness run. It encodes expectations as small fixture files plus post-run assertions.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `configure.ac`, `Makefile.am`, `sub/Makefile.am`, `README-alpha.md`, `sub/README-alpha.md`, `sub/README`, `AUTHORS.md`, `ChangeLog.md`, plus 5 more fixture paths; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it iterates over variant flags or generated fixture combinations to cover multiple parser paths; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `test`, `mkdir`, `aclocal`, `automake`, `./configure`.

## Integration Points
- The main integration point is the generated Automake project skeleton created in the temporary directory and then exercised through standard make targets.

## Risks
- Most risk is maintenance risk: the script is short, but it hard-codes exact harness behavior and fixture names, so adjacent harness refactors can invalidate the expectations.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE`; `./configure`.
- Secondary verification signals include file existence or numeric assertions via `test`.
- The test also probes build-system switches such as `AM_INIT_AUTOMAKE`.
