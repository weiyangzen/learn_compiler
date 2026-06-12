# Research: sources/automake/t/ccnoco-deps.sh

## Purpose
Extends the no-`-c -o` scenario to dependency tracking so object generation and depfile handling remain correct with losing compilers.

## Important APIs/Data Structures
- Sourced helpers: `test-init.sh`.
- Important macros/variables touched: `EXEEXT`, `AC_PROG_CC`, `AC_OUTPUT`.
- Harness/tool entry points used directly: `cross_compiling`.
- Important APIs are the fake `CC=$am_testaux_builddir/cc-no-c-o` compiler, generated `configure.ac`/`Makefile.am` fragments, Autotools probes that log whether `-c -o` is supported, and build/distribution targets executed with `$MAKE` or `run_make`.

## Control Flow
Each test forces the build to use a compiler wrapper that rejects `-c -o`, then drives a small program or library project through `configure` and `make`. Variants differ in whether they emphasize dependency files, libraries, libtool integration, VPATH builds, or `subdir-objects` corner cases, but all verify that generated rules route through the correct fallback logic.

## Dependencies
- Direct helper dependencies: `test-init.sh`.
- External toolchain touchpoints: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$MAKE`.
- These scripts depend on the main harness, a working host compiler to bootstrap the fake losing compiler scenario, Autotools, and in some variants libtool and distcheck/install paths.

## Integration Points
This family protects the seam between configure-time compiler capability detection and Automake's generated compile/link rules. It also indirectly exercises the shipped `compile` helper script.

## Risks
The tests encode old compiler-compatibility behavior that modern environments rarely hit, so regressions can lurk unnoticed without them. VPATH and `subdir-objects` cases are especially risk-prone because path rewriting and wrapper invocation must stay consistent.

## Test/Build Signals
- Prominent assertions/helpers visible in the source include `cross_compiling`.
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the Check that dependency tracking can also work with compilers that.
- Signals include `configure` output explicitly reporting lack of `-c -o` support, successful builds under that constraint, absence of bogus `mv ... same file` diagnostics, and successful `distcheck` in the positive variants.
