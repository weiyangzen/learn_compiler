# Research: sources/automake/t/tap-driver-stderr.sh

## Purpose
Unit test on TAP driver: - error messages from awk/shell/perl goes to the console The script relies on `tap-setup.sh` or `fetch_tap_driver` to exercise Automake's TAP driver, log collation, result mapping, and parser edge cases.

## Important APIs/Data Structures
- The script mostly uses the shared shell harness API and simple heredoc-built fixture files rather than complex internal data structures.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- It fetches the TAP driver explicitly, then writes a custom `Makefile.am`/test set around that driver.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- `fetch_tap_driver` is required to stage the TAP log driver script used by the test project.

## Integration Points
- Testsuite logging files such as `.log`, `.trs`, or `test-suite.log` are treated as integration artifacts between the TAP driver and Automake's test harness.

## Risks
- TAP expectations mix parser semantics with presentation rules; changes in logging or normalization can shift pass/error classifications unexpectedly.

## Test/Build Signals
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `test $st -eq 0`; `$FGREP 'Hello, World!' stderr stdout && exit 1`; `$FGREP $tst.$suf stderr`.
