# Research: sources/gcc/gcc/testsuite/jit.dg/all-non-failing-tests.h

## Purpose
This header aggregates many non-failing libgccjit tests into one combined translation unit. It is infrastructure for stress-testing context state by including many individual testcases, renaming their hooks, and exposing them through a shared registry.

## Important APIs/Data Structures
- Defines `COMBINED_TEST` so included test files suppress the normal harness main/driver glue.
- Repeated macro renaming pattern: `#define create_code ...`, `#define verify_code ...`, include a testcase, then `#undef` both names.
- `struct testcase` stores testcase name plus `create_code` and `verify_code` function pointers.
- `const struct testcase testcases[]` enumerates the selected tests, and `num_testcases` gives the array size.
- Comments document why some tests are excluded: target specificity, missing `verify_code`, or context-wide option side effects.

## Control Flow
- Preprocessor flow dominates: each included source file is compiled into the same unit with unique hook names.
- After inclusion, the header materializes a static registry array used by `test-combination.c` and related drivers.
- Consumers iterate `testcases[]` and invoke each hook against a shared `gcc_jit_context` or shared process.

## Dependencies
- Depends on the individual `test-*.c` files it includes, plus the shared `harness.h` conventions those files use.
- Used directly by `test-combination.c` and `test-threads.c` as stated in the header comment.

## Integration Points
- Central integration point for “combined” libgccjit stress testing.
- Encodes policy about which tests are safe to compose in one context and which must remain isolated.
- The registry names provide human-readable identifiers for combined test output.

## Risks
- Because it literally includes `.c` files, any incompatible static symbol or hidden assumption in one testcase can break the whole aggregate build.
- Exclusion comments are part of the correctness contract; if a previously isolated testcase is added without care, context-wide options can contaminate neighbors.
- The file can drift out of sync with the available tests if new positive cases are not registered here.

## Test/Build Signals
- Successful compilation and execution of the combined driver indicate that the selected libgccjit tests coexist without state leakage.
- `num_testcases` and the explicit exclusion comments make the selection process auditable.
