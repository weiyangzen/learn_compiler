# Research: sources/automake/t/testsuite-summary-header.sh

## Purpose
This shell test exercises `testsuite-summary-header.sh` by building a focused regression scenario around Check that we can override the "Testsuite summary" header line, per bug#11745. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-lib.sh`, `testsuite-summary-checks.sh` supply the shared test environment and helper functions.
- Key shell variables: `use_colors` drive fixture selection, harness flags, or expected outcome modes.
- Local shell helpers: `do_header_check()` package repeated setup, recheck, or assertion logic inside the script.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it uses local helper functions to collapse repeated recheck or assertion sequences; then it invokes `run_make` for `check`, `recheck`, install/uninstall, or format-specific build targets; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-lib.sh`, `testsuite-summary-checks.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `./configure`, `cat`, `run_make`, `test`.

## Integration Points
- The main integration point is the generated Automake project skeleton created in the temporary directory and then exercised through standard make targets.

## Risks
- Most risk is maintenance risk: the script is short, but it hard-codes exact harness behavior and fixture names, so adjacent harness refactors can invalidate the expectations.

## Test/Build Signals
- Primary execution signals come from: `./configure`; `run_make -O -e IGNORE check "$1"`.
- The test also probes build-system switches such as `TESTS`, `FAIL`, `IGNORE`.
