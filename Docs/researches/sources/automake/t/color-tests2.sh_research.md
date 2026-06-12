# Research: sources/automake/t/color-tests2.sh

## Purpose
Companion to `color-tests.sh` that uses `expect` to validate color decisions in a pseudo-terminal-aware environment.

## Important APIs/Data Structures
- Local shell functions: `test_color`, `test_no_color`, `our_make`.
- Sourced helpers: `test-init.sh`.
- Important macros/variables touched: `TESTS`, `serial-tests`, `AM_COLOR_TESTS`, `AC_OUTPUT`, `check_SCRIPTS`, `XFAIL_TESTS`.
- Harness/tool entry points used directly: `skip_`.
- Important APIs are `AM_COLOR_TESTS`, `AUTOMAKE_OPTIONS = color-tests`, `TESTS`, `XFAIL_TESTS`, helper functions like `test_color` and `test_no_color`, and the normal Autotools/check pipeline. `color-tests2.sh` also adds an `expect` driver to emulate terminal behavior more realistically.

## Control Flow
The family synthesizes a suite of passing, failing, skipped, xfail, xpass, and erroring tests, configures the project, and then runs `make check` under different terminal/color settings. The scripts compare captured output against expectations about ANSI escapes, summary formatting, and whether color should be suppressed or forced.

## Dependencies
- Direct helper dependencies: `test-init.sh`.
- External toolchain touchpoints: `$MAKE`, `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`.
- They depend on the harness, Autotools, `make`, shell scripts used as fake tests, and for `color-tests2.sh` the external `expect` program. Terminal-related environment variables like `TERM` and `AM_COLOR_TESTS` are central inputs.

## Integration Points
These tests protect Automake's presentation layer for test results, which is shared between the generated test harness, summary logic, and terminal-detection behavior.

## Risks
Color tests are intrinsically brittle because they encode escape sequences and terminal heuristics. Keeping `color-tests.sh` and `color-tests2.sh` synchronized is explicitly called out in comments, which signals maintenance risk.

## Test/Build Signals
- Prominent assertions/helpers visible in the source include `skip_`.
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the Test Automake TESTS color output, using the expect(1) program..
- Signals are captured `make check` output, presence or absence of ANSI escape sequences, correct summary coloring, and acceptance of the `color-tests` option in generated files.
