# Research: sources/automake/t/clean.sh

## Purpose
Basic regression test for generated clean rules. It verifies that Automake emits the expected cleanup machinery and that the relevant target remains visible in `Makefile.in`.

## Important APIs/Data Structures
- Sourced helpers: `test-init.sh`.
- Important macros/variables touched: `clean`.
- The script mainly uses generated `Makefile.am` input, `aclocal`/`automake`, and `grep` over `Makefile.in`.

## Control Flow
It writes a small fixture, runs Automake, and inspects the generated makefile for clean-target behavior rather than driving a full build.

## Dependencies
- Direct helper dependencies: `test-init.sh`.
- External toolchain touchpoints: `$ACLOCAL`, `$AUTOMAKE`.
- Dependencies are minimal: the test harness, Automake entrypoints, and text filters.

## Integration Points
It complements more integrated build tests by checking that clean-target generation still exists even before a real project is configured or built.

## Risks
Because it is a structure test, it can become stale if internal makefile templates are renamed while external behavior stays equivalent. Even so, it is useful for catching outright omissions in generated clean rules.

## Test/Build Signals
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the Test to make sure a clean target depends on previous one..
- The key signal is the presence of the expected clean-related text in `Makefile.in`.
