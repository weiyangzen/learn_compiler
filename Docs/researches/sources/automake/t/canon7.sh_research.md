# Research: sources/automake/t/canon7.sh

## Purpose
Stress-tests canonicalization across programs, static libraries, libtool libraries, unusual filenames, and cross-compiling conditional paths.

## Important APIs/Data Structures
- Sourced helpers: `test-init.sh`.
- Important macros/variables touched: `AC_PROG_CC`, `AM_PROG_AR`, `AC_PROG_LIBTOOL`, `AM_CONDITIONAL`, `AC_OUTPUT`, `EXEEXT`, `distcheck`.
- Harness/tool entry points used directly: `cross_compiling`, `skip_`.
- Important APIs are generated `Makefile.am` variables with program/library-specific suffixes, Autotools execution, and file-content assertions against `Makefile.in` or built outputs. Several variants also use `EXEEXT`, `AM_CONDITIONAL`, or real `make`/`distcheck` flows to validate the normalized names end to end.

## Control Flow
The family generally writes a small project with intentionally awkward names, runs `aclocal` and `automake` (plus `autoconf`/`configure`/`make` in the deeper variants), and then checks either that Automake rejects the raw spelling or that generated output uses the canonicalized spelling consistently. `canon7.sh` extends this into a full build-and-run scenario with static and libtool libraries.

## Dependencies
- Direct helper dependencies: `test-init.sh`.
- External toolchain touchpoints: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$MAKE`.
- Dependencies vary by variant but center on `test-init.sh`, Autotools, `grep`, and for the heavier cases a C compiler, `libtoolize`, and `make`.

## Integration Points
These tests protect the name-normalization layer that maps user-visible targets like `foo-bar` into internal variable stems. That layer affects many later generators, so canonicalization bugs can fan out broadly.

## Risks
Canonicalization logic often accumulates special cases for Texinfo, libraries, or punctuation-heavy names. Stress variants like `canon7.sh` are particularly valuable because subtle mismatches can appear only when names reach compile, link, or recursive rule generation.

## Test/Build Signals
- Prominent assertions/helpers visible in the source include `cross_compiling`, `skip_`.
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the Stress test on canonicalization..
- Signals include targeted diagnostics suggesting the normalized variable name, absence of raw names in `Makefile.in`, successful execution of oddly named binaries/libraries, and positive `distcheck` results in the end-to-end variant.
