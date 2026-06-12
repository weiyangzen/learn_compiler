# Research: sources/automake/t/c-demo.sh

## Purpose
Large end-to-end demo build that exercises a realistic Automake project with recursive directories, conditionals, convenience/static/libtool libraries, generated headers, and optional tests. It acts as a smoke test for many features interacting at once.

## Important APIs/Data Structures
- Sourced helpers: `test-init.sh`.
- Important macros/variables touched: `SUBDIRS`, `AM_INIT_AUTOMAKE`, `AC_PROG_CC`, `AM_PROG_AR`, `AM_CONDITIONAL`, `AC_CONFIG_FILES`, `AC_OUTPUT`, `clean`, `BUILT_SOURCES`, `AUTOMAKE_OPTIONS`.
- Harness/tool entry points used directly: `cross_compiling`.
- Important APIs are `AM_INIT_AUTOMAKE`, `AM_CONDITIONAL`, `AM_PROG_AR`, recursive `SUBDIRS`, `BUILT_SOURCES`, normal and libtool library declarations, and standard `make`/`distcheck` execution. The test's data model is a multi-directory synthetic C project rather than a single edge-case file.

## Control Flow
The script writes a substantial `configure.ac` plus multiple `Makefile.am` and C source files, runs the full Autotools chain, configures the tree, and builds/tests/distributes it under different conditions. It uses both direct compilation checks and higher-level recursive target validation to confirm the generated project behaves like a normal package.

## Dependencies
- Direct helper dependencies: `test-init.sh`.
- External toolchain touchpoints: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$MAKE`.
- It depends on the full shell harness, Autotools, a working C compiler, `libtoolize` support in some paths, recursive make, and distcheck/install infrastructure.

## Integration Points
This is one of the strongest integration points in the subset because it binds together parser features, recursive makefile generation, generated sources, and distribution logic in a single realistic package.

## Risks
The breadth is valuable but also makes failures harder to localize; a regression in conditionals, `BUILT_SOURCES`, library rules, or recursion can all surface here. Because the fixture is larger than most tests, subtle stale-file or ordering bugs are easier to expose.

## Test/Build Signals
- Prominent assertions/helpers visible in the source include `cross_compiling`.
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the Demo on C support, also testing automatic dependency tracking,.
- Signals include successful configure/build/test cycles, correct recursive output, generated-file creation, and successful `distcheck` for the synthetic package.
