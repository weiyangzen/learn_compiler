# Research: sources/dtc/tests/Makefile.tests

## Purpose
Defines the make-based build and check topology for the DTC/libfdt tests. It enumerates test executables, tree fixtures, clean targets, dependency includes, and the shell entry points for `check`, `checkm`, and `checkv`.

## Important APIs/Data Structures
- Variable groups such as `LIB_TESTS_L`, `LIBTREE_TESTS_L`, `DL_LIB_TESTS_L`, `TESTS_TREES_L`, `TESTS_DEPFILES`, and `TESTS_CLEANFILES_L` are the central data structures; they describe what gets built, linked, cleaned, and run.
- Pattern-derived variables like `LIB_TESTS = $(LIB_TESTS_L:%=$(TESTS_PREFIX)%)` are the key API between raw test names and actual prefixed build outputs.
- Targets `tests`, `check`, `checkm`, `checkv`, and `tests_clean` are the externally meaningful control points.

## Control Flow
- The file first classifies tests into regular libfdt tests, tree-driven tests, and dynamically linked tests.
- Link rules then attach shared helpers such as `testutils.o`, `trees.o`, `util.o`, and `$(LIBFDT_dep)`.
- `$(TESTS_TREES)` depends on `dumptrees`, so generated DTB fixtures are built before the runtime harness runs `run_tests.sh`.
- `check*` targets ultimately change into the tests directory and delegate orchestration to `run_tests.sh` with optional valgrind/verbose switches.

## Dependencies
- Depends on the broader make environment supplying variables like `TESTS_PREFIX`, `LIBFDT_dep`, `LINK.c`, `VECHO`, `STATIC_BUILD`, `NO_VALGRIND`, and `DEPTARGETS`.
- Consumes `run_tests.sh`, `testutils.o`, `trees.o`, and the enumerated C sources/fixtures in the listed tests directory.

## Integration Points
- This file is the registration point for most listed `.c` tests and for generated tree fixtures such as `test_tree1.dtb`.
- It coordinates with `run_tests.sh` as the runtime harness and with the C helper layer in `testutils.c`/`tests.h` for executable behavior.

## Risks
- Test lists are duplicated conceptually across make and Meson; drift can cause one build system to miss coverage that the other includes.
- Dynamic-loader tests are conditional on `STATIC_BUILD`, so platform/build-mode differences change effective coverage.

## Test/Build Signals
- Build and test coverage comes from this file wiring binaries, fixtures, and harness invocations together rather than from its own executable output.
