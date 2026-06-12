# Research: sources/automake/t/tap-recheck-logs.sh

## Purpose
This shell test exercises `tap-recheck-logs.sh` by building a focused regression scenario around TAP support: - RECHECK_LOGS. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh`, `tap-setup.sh` supply the shared test environment and helper functions.
- Local shell helpers: `grep_summary()` package repeated setup, recheck, or assertion logic inside the script.
- Fixture artifacts are created in-place, including `Makefile.am`, `foo.test`, `bar.test`, `baz.test`, `zardoz`, `older`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it uses local helper functions to collapse repeated recheck or assertion sequences; then it invokes `run_make` for `check`, `recheck`, install/uninstall, or format-specific build targets; then it validates stdout, log files, counts, and file-system side effects with shell assertions.
- A second execution phase exercises incremental behavior by removing logs, touching timestamps, or calling `recheck` so that only selected tests are rerun while previous results are still summarized.

## Dependencies
- Shared shell helpers from `test-init.sh`, `tap-setup.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `grep`, `run_make`, `test`, `rm`, `$sleep`, `touch`.

## Integration Points
- The script integrates with Automake's TAP harness, especially how generated log drivers translate raw TAP streams into console progress lines, `.log` files, `.trs` metadata, and testsuite summaries.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.
- Timestamp-sensitive phases can be flaky on slow or coarse-grained file systems because rerun decisions depend on mtime ordering.
- The case targets parser edge conditions; if the TAP classifier changes precedence between skip, bailout, and plan errors, multiple assertions in the file can need coordinated updates.

## Test/Build Signals
- Primary execution signals come from: `run_make -e FAIL check`; `run_make -O -e FAIL check RECHECK_LOGS=`; `$sleep`; `run_make -O -e FAIL check RECHECK_LOGS=foo.log`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`, file existence or numeric assertions via `test`.
- The test also probes build-system switches such as `TESTS`, `RECHECK_LOGS`, `FAIL`.
