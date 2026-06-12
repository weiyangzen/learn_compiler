# Research: sources/automake/t/upc2.sh

## Purpose
This shell test exercises `upc2.sh` by building a focused regression scenario around Test that Automake suggests using AM_PROG_UPC if Unified Parallel C sources are used. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `echo`, `cat`, `aclocal`, `grep`.

## Integration Points
- UPC cases exercise Automake's language support for `.upc` sources and mixed-language build rules.

## Risks
- Most risk is maintenance risk: the script is short, but it hard-codes exact harness behavior and fixture names, so adjacent harness refactors can invalidate the expectations.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`.
