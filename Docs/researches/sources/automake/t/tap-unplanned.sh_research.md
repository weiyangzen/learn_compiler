# Research: sources/automake/t/tap-unplanned.sh

## Purpose
This shell test exercises `tap-unplanned.sh` by building a focused regression scenario around TAP support: - unplanned tests are properly reported as errors. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh`, `tap-setup.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `all.test`, `t`, `exp`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.
- `count_test_results` is the main result-summary API: the script compares aggregated PASS/FAIL/XFAIL/SKIP/ERROR counts against an expected distribution.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it iterates over variant flags or generated fixture combinations to cover multiple parser paths; then it invokes `run_make` for `check`, `recheck`, install/uninstall, or format-specific build targets; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh`, `tap-setup.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `run_make`, `count_test_results`, `grep`, `echo`, `sed`, `diff`, `test`.

## Integration Points
- The script integrates with Automake's TAP harness, especially how generated log drivers translate raw TAP streams into console progress lines, `.log` files, `.trs` metadata, and testsuite summaries.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.
- The case targets parser edge conditions; if the TAP classifier changes precedence between skip, bailout, and plan errors, multiple assertions in the file can need coordinated updates.

## Test/Build Signals
- Primary execution signals come from: `run_make -O -e FAIL check`; `run_make -O -e FAIL XFAIL_TESTS=all.test check`.
- Expected aggregate result distributions are asserted with `count_test_results`, including `total=3 pass=1 fail=0 xpass=0 xfail=0 skip=0 error=2`; `total=4 pass=2 fail=0 xpass=0 xfail=0 skip=0 error=2`; `total=6 pass=0 fail=0 xpass=0 xfail=1 skip=1 error=4`; and later rerun counts.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`, golden-file comparisons via `diff`.
- The test also probes build-system switches such as `TESTS`, `XFAIL_TESTS`, `FAIL`.
