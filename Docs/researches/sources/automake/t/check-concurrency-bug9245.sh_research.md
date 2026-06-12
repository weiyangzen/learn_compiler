# Research: sources/automake/t/check-concurrency-bug9245.sh

## Purpose
Regression test for a concurrency bug in the test harness or `make check` scheduling, ensuring parallel or repeated test execution no longer races incorrectly.

## Important APIs/Data Structures
- Sourced helpers: `test-init.sh`.
- Important macros/variables touched: `AC_OUTPUT`, `TESTS`.
- Harness/tool entry points used directly: `skip_`, `run_make`.
- Important APIs across the family are `TESTS`, `XFAIL_TESTS`, `check_PROGRAMS`, `check_SCRIPTS`, `AM_TESTS_FD_REDIRECT`, `run_make`, `count_test_results`, and in some cases `EXEEXT`, recursive `SUBDIRS`, or DejaGnu-specific variables. The generated `configure.ac`/`Makefile.am` fixtures encode the exact harness shape under test.

## Control Flow
Each variant writes a minimal project that stresses one `make check` behavior, runs the needed Autotools commands, optionally configures/builds in-tree or out-of-tree, and then invokes `make check` or inspects `Makefile.in`. Assertions target target dependencies, test enumeration, exit codes, summary counts, descriptor redirections, or recursive failure propagation depending on the scenario.

## Dependencies
- Direct helper dependencies: `test-init.sh`.
- External toolchain touchpoints: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$MAKE`.
- All variants depend on the harness and Autotools; several also depend on a C compiler, recursive make, or DejaGnu. The more integrated scripts use `run_make` to capture and normalize outputs.

## Integration Points
This family protects Automake's user-facing test harness generation. It links makefile generation, variable substitution, per-test execution semantics, and summary reporting into one contract.

## Risks
`make check` touches many features at once, so regressions can appear in subtle combinations such as `EXEEXT` with substitution, builddir tests, or `-k` recursion. Output-sensitive summary and descriptor tests are particularly brittle but high value because they encode observable user behavior.

## Test/Build Signals
- Prominent assertions/helpers visible in the source include `skip_`, `run_make`.
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the Look for a bug where FreeBSD make in concurrent mode reported success.
- Signals vary by variant: expected `Makefile.in` fragments, `make check` exit codes, exact summary counts, presence of redirected descriptor files, correct expanded test lists, and successful in-tree/VPATH execution.
