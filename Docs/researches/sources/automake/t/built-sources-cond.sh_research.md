# Research: sources/automake/t/built-sources-cond.sh

## Purpose
Checks how `BUILT_SOURCES` interacts with `AM_CONDITIONAL`-controlled additions and whether cleanups track the active branches correctly.

## Important APIs/Data Structures
- Local shell functions: `cleanup`.
- Sourced helpers: `test-init.sh`.
- Important macros/variables touched: `BUILT_SOURCES`, `AM_CONDITIONAL`, `AC_OUTPUT`, `clean`.
- Important data structures are the generated `configure.ac` and `Makefile.am` fragments that declare `BUILT_SOURCES`, sometimes alongside `SUBDIRS`, `TESTS`, or install targets. The tests mainly drive `run_make`, plain `$MAKE`, and the standard Autotools chain.

## Control Flow
Each variant synthesizes a small project with generated prerequisite files, runs `aclocal`/`autoconf`/`automake`, configures the tree, and invokes the target relevant to the scenario (`check`, `install`, `install-exec`, plain build, or negative dry-run). Assertions then verify that generated prerequisites existed, were built in the right phase, or did not trigger runaway recursion.

## Dependencies
- Direct helper dependencies: `test-init.sh`.
- External toolchain touchpoints: `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`, `$MAKE`.
- These tests depend on the harness, Autotools, make, and shell-file operations. Conditional variants additionally depend on `AM_CONDITIONAL` expansion, and recursive variants depend on correct `SUBDIRS` traversal.

## Integration Points
The family covers the contract between Automake's dependency graph generation and user-declared generated prerequisites. It is especially important because `BUILT_SOURCES` influences more than the default `all` target.

## Risks
Ordering bugs here are easy to reintroduce because they often involve generated targets outside the usual compile path. Recursive and install/check-specific variants also catch target-specific dependency gaps that simple build tests would miss.

## Test/Build Signals
- The file's opening comments frame the scenario as: it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the Interaction of BUILT_SOURCES with conditionals..
- Signals include successful target execution, presence of generated include or script files before use, correct behavior under conditional branches, and in the fork-bomb regression the absence of recursive explosion under `make -n` and real builds.
