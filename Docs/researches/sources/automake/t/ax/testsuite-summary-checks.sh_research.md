# Research: sources/automake/t/ax/testsuite-summary-checks.sh

## Purpose
Parameterized summary-format checker for the shell/parallel test harness. It verifies that `make check` summary counts and coloring agree with the chosen `TESTS` and `XFAIL_TESTS` values.

## Important APIs/Data Structures
- Local shell functions: `do_check`.
- Sourced helpers: `test-init.sh`.
- Important macros/variables touched: `AM_COLOR_TESTS`, `AM_INIT_AUTOMAKE`, `AC_CONFIG_FILES`, `AC_OUTPUT`, `TESTS`, `XFAIL_TESTS`.
- Harness/tool entry points used directly: `run_make`.
- The main local API is `do_check`, which runs `make check` with overridden `TESTS` and `XFAIL_TESTS` and compares the produced summary against an expected block. Important variables include `tests`, `xfail_tests`, and optional `AM_COLOR_TESTS=always`.

## Control Flow
The script writes a tiny project whose test results are driven by make targets, builds the Autotools inputs, and then repeatedly invokes `do_check` with different variable combinations. Each invocation captures output, extracts the summary section, and validates result totals.

## Dependencies
- Direct helper dependencies: `test-init.sh`.
- External toolchain touchpoints: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`.
- It depends on `test-init.sh`, Autotools, `run_make`, and the same summary extraction path used by TAP summary tests. Color-related paths also depend on terminal environment variables and escape conventions from the harness.

## Integration Points
Where `tap-summary-aux.sh` validates TAP transcript summaries, this script validates summary generation for normal shell-driven tests. Together they cover two user-visible summary pipelines.

## Risks
Like other presentation tests, it is sensitive to formatting churn, exact counter labels, and ordering. It also assumes that overriding `TESTS` and `XFAIL_TESTS` at make time remains a supported and stable interface.

## Test/Build Signals
- Prominent assertions/helpers visible in the source include `run_make`.
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the Check the testsuite summary with the parallel test harness.  This.
- Expected signals are the `make check` exit code, extracted summary text, and exact pass/fail/skip/xfail/xpass/error counts for each scenario.
