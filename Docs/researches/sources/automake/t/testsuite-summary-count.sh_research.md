# Research: sources/automake/t/testsuite-summary-count.sh

## Purpose
This shell test exercises `testsuite-summary-count.sh` by building a focused regression scenario around Check test counts in the testsuite summary. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-lib.sh`, `testsuite-summary-checks.sh` supply the shared test environment and helper functions.
- Key shell variables: `use_colors` drive fixture selection, harness flags, or expected outcome modes.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-lib.sh`, `testsuite-summary-checks.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `./configure`.

## Integration Points
- The main integration point is the generated Automake project skeleton created in the temporary directory and then exercised through standard make targets.

## Risks
- Most risk is maintenance risk: the script is short, but it hard-codes exact harness behavior and fixture names, so adjacent harness refactors can invalidate the expectations.

## Test/Build Signals
- Primary execution signals come from: `./configure`.
- The test also probes build-system switches such as `FAIL`.
