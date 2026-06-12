# Research: sources/automake/t/backcompat-acout.sh

## Purpose
Checks backward compatibility around how `AM_INIT_AUTOMAKE` cooperates with `AC_OUTPUT` and how generated Autoconf input files are interpreted after repeated rewrites.

## Important APIs/Data Structures
- Sourced helpers: `test-init.sh`.
- Important macros/variables touched: `AC_OUTPUT`, `AM_INIT_AUTOMAKE`, `AC_CONFIG_FILES`.
- The key APIs are `unindent`, `AUTOMAKE`/`ACLOCAL`/`AUTOCONF` execution, generated `configure.ac` or `configure.in` fragments, and assertions over `configure`, `Makefile`, or `config.status` output. Data structures are mostly the hand-written macro argument combinations under test.

## Control Flow
Each script rewrites Autoconf input files to represent one or more legacy calling forms, runs the needed Autotools, and then validates either successful configuration or the absence of unwanted text in generated files. The later numbered variants tend to loop through multiple compatibility combinations rather than a single one-shot scenario.

## Dependencies
- Direct helper dependencies: `test-init.sh`.
- External toolchain touchpoints: `$ACLOCAL`, `$AUTOMAKE`.
- They depend on `test-init.sh`, Autotools executables, and shell assertions like `grep`, `test`, and occasionally `make`/`distcheck` for end-to-end validation.

## Integration Points
These tests sit at the boundary between modern Automake internals and historical user input. They protect upgrade paths for old projects that still use deprecated macro signatures or file naming conventions.

## Risks
Compatibility coverage is broad but fragile because it codifies historical behavior that current maintainers may be tempted to simplify away. Regressions here usually surface only for legacy projects, not for modern internal test trees.

## Test/Build Signals
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the Backward-compatibility: AC_OUTPUT with arguments..
- Signals are generated file contents, successful `./configure` runs, absence of obsolete strings in `Makefile.in`/`configure`/`config.status`, and in `backcompat6.sh` a successful real build/configure flow under old conventions.
