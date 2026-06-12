# Research: sources/automake/t/colon.sh

## Purpose
General regression for handling filenames or `AC_CONFIG_FILES` entries that contain `:` separators.

## Important APIs/Data Structures
- Sourced helpers: `test-init.sh`.
- Important macros/variables touched: `AC_OUTPUT`, `AC_CONFIG_FILES`, `distcheck`.
- Important APIs are `AC_CONFIG_FILES` with colon mappings, generated intermediate files like `zardoz.in` or `version.good`, `configure`/`make`/`distcheck`, and helper assertions over dependency propagation. Several variants use real rebuilds and timestamp-sensitive edits rather than static greps only.

## Control Flow
The family writes Autoconf inputs that map outputs to alternate source templates with colon syntax, runs Autotools, and then validates both generated file contents and rebuild dependencies. The deeper variants configure the project, edit prerequisite files, invoke `make`, and verify exactly which targets are refreshed or left untouched.

## Dependencies
- Direct helper dependencies: `test-init.sh`.
- External toolchain touchpoints: `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`, `$MAKE`.
- Dependencies include the main harness, Autotools, make, `grep`, `sed`, and in rebuild-sensitive variants the harness' sleep helper to separate timestamps.

## Integration Points
These tests sit at the junction of Autoconf file mapping syntax and Automake-generated dependency rules. They ensure Automake respects colon-mapped configured files instead of collapsing them to ambiguous basenames.

## Risks
Dependency rules around configured outputs are historically fragile, especially in VPATH builds and with non-GNU make. The more exact grepping checks may also need occasional updates if internal template layout changes while semantics remain the same.

## Test/Build Signals
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the Test for bug reported by Nyul Laszlo.  When using the ":" syntax in.
- Signals include successful generation of mapped files, absence of stray raw basenames, correct rebuilds when source templates change, lack of rebuilds when unrelated targets are made, and successful `distcheck` in the positive variants.
