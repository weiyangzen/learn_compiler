# Research: sources/automake/t/tap-todo-skip-whitespace.sh

## Purpose
This shell test exercises `tap-todo-skip-whitespace.sh` by building a focused regression scenario around TAP support: - normalization of whitespace in console testsuite progress associated with TODO and SKIP directives. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh`, `tap-setup.sh` supply the shared test environment and helper functions.
- Local shell helpers: `my_make_check()` package repeated setup, recheck, or assertion logic inside the script.
- Fixture artifacts are created in-place, including `stub.tap`, `stub.exp`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.
- `count_test_results` is the main result-summary API: the script compares aggregated PASS/FAIL/XFAIL/SKIP/ERROR counts against an expected distribution.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it uses local helper functions to collapse repeated recheck or assertion sequences; then it invokes `run_make` for `check`, `recheck`, install/uninstall, or format-specific build targets; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh`, `tap-setup.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `run_make`, `count_test_results`, `diff`, `(echo`, `sed`.

## Integration Points
- The script integrates with Automake's TAP harness, especially how generated log drivers translate raw TAP streams into console progress lines, `.log` files, `.trs` metadata, and testsuite summaries.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.

## Test/Build Signals
- Primary execution signals come from: `run_make -O -e IGNORE check`.
- Expected aggregate result distributions are asserted with `count_test_results`, including `total=15 pass=0 fail=0 error=0 \`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`, golden-file comparisons via `diff`.
- The test also probes build-system switches such as `FAIL`, `IGNORE`.
