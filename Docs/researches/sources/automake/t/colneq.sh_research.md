# Research: sources/automake/t/colneq.sh

## Purpose
Negative parser test for malformed uses of `:=` or related assignment syntax in `Makefile.am`.

## Important APIs/Data Structures
- Sourced helpers: `test-init.sh`.
- Harness/tool entry points used directly: `AUTOMAKE_fails`.
- Important artifacts are the generated `configure.ac`/`Makefile.am`, Automake invocation, and either `AUTOMAKE_fails` or post-generation `make`/`grep` assertions. No local helper functions are defined.

## Control Flow
The family writes small fixtures using `:=`-like constructs, runs Autotools, and then either expects Automake to reject the syntax or confirms the generated project preserves the intended semantics.

## Dependencies
- Direct helper dependencies: `test-init.sh`.
- External toolchain touchpoints: `$ACLOCAL`, `$AUTOMAKE`.
- These scripts depend on the test harness, Autotools commands, and simple shell assertions.

## Integration Points
They defend Automake's parser and variable-expansion semantics around assignment forms that differ from plain recursive `=` usage.

## Risks
Assignment parsing bugs can be subtle because the generator may accept input but rewrite it incorrectly. Negative and positive variants together are necessary to distinguish rejection bugs from silent semantic changes.

## Test/Build Signals
- Prominent assertions/helpers visible in the source include `AUTOMAKE_fails`.
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the Test that := definitions produce warnings, but otherwise work..
- Signals are Automake diagnostics for invalid forms or successful configure/build output proving the accepted form behaves as intended.
