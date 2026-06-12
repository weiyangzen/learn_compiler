# Research: sources/gcc/gcc/selftest-run-tests.cc

## Purpose
This file provides the concrete implementation of `selftest::run_tests()`, split out from `selftest.cc` so it can reference tests across the whole GCC source tree without forcing the lower-level `selftest.o` object to depend on all front-end and middle-end objects.

## Important APIs/data structures
- `selftest::run_tests()`: the single entry point that executes GCC's selftest suite.
- `path_to_selftest_files`: initialized from `flag_self_test` so tests can locate fixture files.
- `test_runner`: stack object whose destructor prints pass counts and elapsed time.
- Numerous suite entry points such as `selftest_cc_tests`, `bitmap_cc_tests`, `tree_cc_tests`, `simple_diagnostic_path_cc_tests`, and analyzer/diagnostic hooks.

## Control flow
- Copies `flag_self_test` into `path_to_selftest_files`.
- Constructs `test_runner r("-fself-test")` to time the run and summarize it on scope exit.
- Invokes test families in a hand-written dependency order: selftest sanity checks first, then low-level containers/utilities, mid-level IR/data structures, diagnostics, higher-level subsystems, target hooks, language hooks, text-art tests, and analyzer tests.
- Forces a final `ggc_collect(GGC_COLLECT_FORCE)` to expose GC/finalizer issues before returning.

## Dependencies
- Pulls in broad GCC infrastructure: `tree.h`, `target.h`, `langhooks.h`, `options.h`, `stringpool.h`, `attribs.h`.
- Depends on specialized selftest aggregators from `analyzer/analyzer-selftests.h`, `diagnostics/diagnostics-selftests.h`, and `text-art/selftests.h`.
- Relies on global hooks `targetm.run_target_selftests` and `lang_hooks.run_lang_selftests`.

## Integration points
- Called when GCC is invoked with `-fself-test`.
- Acts as the coordinator between core selftest utilities and subsystem-specific registration-by-convention functions.
- The explicit ordering encodes build/runtime dependencies between test suites.

## Risks
- The suite list is manually maintained; new test families can be omitted if developers forget to wire them in.
- Order matters: moving a suite earlier can break tests that rely on initialized globals, builtins, or prior sanity checks.
- Broad object-file dependencies are the reason this file exists separately; refactors must preserve that linkage boundary.

## Test/build signals
- Compiled only under `CHECKING_P`.
- Reads the `-fself-test=<path>` option via `flag_self_test`.
- Final GC and pass-summary behavior are strong signals that the file is part of GCC's built-in selftest harness rather than the DejaGNU testsuite.
