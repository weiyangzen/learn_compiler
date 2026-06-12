# Research: sources/automake/t/ax/tap-summary-aux.sh

## Purpose
Auxiliary regression driver for the TAP testsuite-summary formatter. It synthesizes TAP transcripts with different result mixes and verifies that Automake prints the right summary, optionally with ANSI color.

## Important APIs/Data Structures
- Local shell functions: `do_check`.
- Sourced helpers: `test-init.sh`.
- Important macros/variables touched: `AM_INIT_AUTOMAKE`, `AC_CONFIG_FILES`, `AC_OUTPUT`, `TEST_LOG_DRIVER`, `TEST_LOG_COMPILER`, `TESTS`, `AM_COLOR_TESTS`.
- Harness/tool entry points used directly: `fetch_tap_driver`, `run_make`.
- Important local API is `do_check`, which takes `--pass` or `--fail`, runs `make check`, extracts the summary with `extract-testsuite-summary.pl`, and compares it with a hand-authored expected block. The test also depends on `fetch_tap_driver`, `run_make`, and shared color escape variables from the harness.

## Control Flow
The script boots a minimal `configure.ac` and `Makefile.am` for a TAP-driven testsuite, runs `aclocal`/`autoconf`/`automake`, configures the tree, then repeatedly rewrites `all.test` with different TAP contents. Each scenario funnels through `do_check`, which captures `stdout`, checks the exit status, extracts the summary region, and compares the actual and expected outputs.

## Dependencies
- Direct helper dependencies: `test-init.sh`.
- External toolchain touchpoints: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`.
- It depends on `test-init.sh`, the fetched `tap-driver`, `run_make`, the Perl summary extractor, and basic diff tools (`cmp` or `diff`). It also relies on `AM_COLOR_TESTS` and terminal settings to exercise colored output.

## Integration Points
This script verifies the contract between the TAP driver, the parallel-tests logging output, and the helper extractor script. It is an integration test for presentation-layer behavior rather than parser internals alone.

## Risks
The expected blocks are intentionally precise, so formatting churn in summary headers, footer text, or ANSI escapes can break the test even when semantics stay constant. The line-oriented extractor also assumes the summary is bracketed by 76-character `=` separators.

## Test/Build Signals
- Prominent assertions/helpers visible in the source include `fetch_tap_driver`, `run_make`.
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the Auxiliary script for tests on TAP support: checking testsuite summary..
- Signals include the `make check` exit code, the generated `stdout` transcript, the extracted `summary.got`, and exact `cmp`/`diff` agreement against the expected summary text.
