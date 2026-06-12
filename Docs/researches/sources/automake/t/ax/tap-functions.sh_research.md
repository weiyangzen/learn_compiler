# Research: sources/automake/t/ax/tap-functions.sh

## Purpose
TAP-emitting overlay for the Automake shell harness. It converts command outcomes into TAP result lines and maintains counters that later summary helpers consume.

## Important APIs/Data Structures
- Local shell functions: `not`, `plan_`, `warn_`, `result_`, `ok_`, `not_ok_`, `skip_`, `skip_row_`.
- Important macros/variables touched: `TESTS`.
- Harness/tool entry points used directly: `plan_`, `result_`, `skip_`, `skip_all_`, `command_ok_`.
- Important APIs are `plan_`, `diag_`, `warn_`, `result_`, `ok_`, `not_ok_`, `skip_`, `skip_row_`, `skip_all_`, `bailout_`, `framework_failure_`, and `command_ok_`. Shared counters include `tap_count_`, `tap_pass_count_`, `tap_skip_count_`, `tap_fail_count_`, `tap_xfail_count_`, and `tap_xpass_count_`.

## Control Flow
Callers optionally declare a plan, emit diagnostics, then report each assertion through `result_` or `command_ok_`. The file updates global counters as a side effect and deliberately avoids subshell-only use for routines that must mutate outer-shell state.

## Dependencies
- It depends on primitives from `test-lib.sh`, especially `seq_` and fatal-exit behavior, but otherwise only needs POSIX shell builtins and `printf`.

## Integration Points
`test-lib.sh` sources this file when `am_test_protocol=tap`, and helper scripts like `tap-summary-aux.sh` and `testsuite-summary-checks.sh` rely on the counters and result formatting it defines.

## Risks
Most functions intentionally mutate global counters, so using them in subshells or changing that contract breaks result accounting. `command_ok_` also carries subtle `set -e` handling to avoid converting real failures into false passes.

## Test/Build Signals
- Prominent assertions/helpers visible in the source include `plan_`, `result_`, `skip_`, `skip_all_`, `command_ok_`.
- The file's opening comments frame the scenario as: -*- shell-script -*- it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the.
- The primary test/build signals are TAP plan lines, `ok`/`not ok` results with `TODO` or `SKIP` directives, and the per-result counters used by higher-level summary checks.
