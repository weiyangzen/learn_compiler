# Research: sources/automake/contrib/tap-driver.pl

## Purpose
This Perl driver adapts TAP-producing tests to Automake's testsuite harness by executing a test command, parsing its TAP stream, reporting console results, and writing a `.trs` result file.

## Important APIs/data structures
- Command-line API requires `--test-name`, `--log-file`, and `--trs-file`, with optional toggles for expected failures, colors, comments, merging, and exit-code handling.
- Global state tracks TAP interpretation in `$testno`, `$bailed_out`, `$plan_seen`, `%cfg`, and the `TAP::Parser` instance.
- Core subroutines are `setup_io`, `setup_parser`, `handle_tap_plan`, `handle_tap_result`, `handle_tap_bailout`, `get_test_exit_message`, `write_test_results`, `report`, `finish`, and `main`.
- A private `TEST_RESULTS` block stores ordered test-result accumulation and derives `must_recheck`, `copy_in_global_log`, and `get_global_test_result`.

## Control flow
Option parsing initializes output behavior, then `main` redirects stdout/stderr to the log file while preserving original console streams, constructs a `TAP::Parser` around the test command, and iterates over TAP events. Each raw line is copied into the log; TAP plans, results, and bailouts are normalized into Automake result classes (`PASS`, `FAIL`, `XPASS`, `XFAIL`, `SKIP`, `ERROR`) via `stringify_result_obj` and the handlers. After the stream ends, the driver checks for missing plans, plan/result count mismatches, and nonzero producer exit status unless ignored, then emits the `.trs` metadata file and exits successfully as a harness adapter.

## Dependencies
- Requires `Getopt::Long` and `TAP::Parser`.
- Produces Automake-compatible `.log` and `.trs` files consumed by the parallel-tests harness.

## Integration points
This file is shipped under `contrib/` for use by Automake's TAP-aware test harness. It translates generic TAP semantics into Automake-specific result bookkeeping such as recheck policy and global-suite log inclusion.

## Risks
- TAP edge cases are subtle: late plans, out-of-order numbering, bailouts, and merged stderr/stdout can all change classification.
- The script intentionally exits zero after writing `.trs`; harness consumers must trust the recorded result state rather than process exit alone.
- Any drift between TAP::Parser behavior and Automake's expected policy can misclassify tests without obvious runtime crashes.

## Test/build signals
- The direct outputs are the console summary lines, the full log file, and the `.trs` keys `:global-test-result:`, `:recheck:`, `:copy-in-global-log:`, and repeated `:test-result:` entries.
- Failures manifest as `ERROR` records for parser setup, missing plans, count mismatches, bailouts, or abnormal test-process exit.
