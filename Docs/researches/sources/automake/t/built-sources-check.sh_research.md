# Research: sources/automake/t/built-sources-check.sh

## Purpose
Verifies that the `check` target respects `$(BUILT_SOURCES)` across recursive directories and generated test assets.

## Important APIs/Data Structures
- Sourced helpers: `test-init.sh`.
- Important macros/variables touched: `BUILT_SOURCES`, `serial-tests`, `AC_CONFIG_FILES`, `AC_OUTPUT`, `SUBDIRS`, `TESTS`, `check_SCRIPTS`, `distcheck`.
- Harness/tool entry points used directly: `run_make`.
- Important data structures are the generated `configure.ac` and `Makefile.am` fragments that declare `BUILT_SOURCES`, sometimes alongside `SUBDIRS`, `TESTS`, or install targets. The tests mainly drive `run_make`, plain `$MAKE`, and the standard Autotools chain.

## Control Flow
Each variant synthesizes a small project with generated prerequisite files, runs `aclocal`/`autoconf`/`automake`, configures the tree, and invokes the target relevant to the scenario (`check`, `install`, `install-exec`, plain build, or negative dry-run). Assertions then verify that generated prerequisites existed, were built in the right phase, or did not trigger runaway recursion.

## Dependencies
- Direct helper dependencies: `test-init.sh`.
- External toolchain touchpoints: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$MAKE`.
- These tests depend on the harness, Autotools, make, and shell-file operations. Conditional variants additionally depend on `AM_CONDITIONAL` expansion, and recursive variants depend on correct `SUBDIRS` traversal.

## Integration Points
The family covers the contract between Automake's dependency graph generation and user-declared generated prerequisites. It is especially important because `BUILT_SOURCES` influences more than the default `all` target.

## Risks
Ordering bugs here are easy to reintroduce because they often involve generated targets outside the usual compile path. Recursive and install/check-specific variants also catch target-specific dependency gaps that simple build tests would miss.

## Test/Build Signals
- Prominent assertions/helpers visible in the source include `run_make`.
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the Make sure 'check:' honors $(BUILT_SOURCES)..
- Signals include successful target execution, presence of generated include or script files before use, correct behavior under conditional branches, and in the fork-bomb regression the absence of recursive explosion under `make -n` and real builds.
