# Research: sources/automake/t/target-cflags.sh

## Purpose
This shell test exercises `target-cflags.sh` by building a focused regression scenario around Test to make sure target specific CFLAGS work Assar Westerlund <assar@sics.se>. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `Makefile.am`, `foo.c`, `bar.c`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it runs generated make targets directly to trigger the behavior under test; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `aclocal`, `automake`, `mkdir`, `../configure`, `./configure`.

## Integration Points
- Target-specific variable tests integrate with Automake's Makefile emission rules, especially how per-target flags and naming collisions are normalized.

## Risks
- Most risk is maintenance risk: the script is short, but it hard-codes exact harness behavior and fixture names, so adjacent harness refactors can invalidate the expectations.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE -a`; `./configure`.
- The test also probes build-system switches such as `AUTOMAKE_OPTIONS`.
