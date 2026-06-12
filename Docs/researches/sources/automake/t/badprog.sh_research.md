# Research: sources/automake/t/badprog.sh

## Purpose
Negative-program-definition test that injects an invalid program-related declaration and verifies Automake reports the right failure.

## Important APIs/Data Structures
- Sourced helpers: `test-init.sh`.
- Important macros/variables touched: `AC_PROG_CC`.
- The scripts use the standard test harness, temporary `configure.ac`/`Makefile.am` fixtures, and `AUTOMAKE_fails` plus `grep`-based diagnostics checks. There are no local helper functions.

## Control Flow
Each script creates a minimal malformed input, runs `aclocal` when needed, invokes Automake expecting failure, and checks stderr for the file/line or invalid-symbol message that should be emitted.

## Dependencies
- Direct helper dependencies: `test-init.sh`.
- External toolchain touchpoints: `$ACLOCAL`, `$AUTOMAKE`.
- Dependencies are limited to `test-init.sh`, Autotools entrypoints, and shell text filters.

## Integration Points
These tests validate the quality of Automake diagnostics, not just that an error occurred. They therefore sit close to the parser/semantic-analysis layer.

## Risks
Diagnostic wording can drift over time, so these tests may need updates when messages become clearer. The line-number assertions are especially brittle but valuable because they protect user debugging experience.

## Test/Build Signals
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the Test to make sure that programs with bad names are properly.
- The core signal is an Automake failure plus a matching stderr pattern that names the offending file, line, variable, or option.
