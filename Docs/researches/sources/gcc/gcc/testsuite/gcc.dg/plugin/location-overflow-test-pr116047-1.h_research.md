# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/location-overflow-test-pr116047-1.h

## Purpose
This header is part of the PR preprocessor/116047 overflow regression. Its purpose is to contribute a nested include structure that stresses `__LINE__` preservation when the plugin pushes source locations near an overflow threshold.

## Important APIs/Data Structures
The file contains only an include of `location-overflow-test-pr116047-2.h`, a `static_assert(__LINE__ == 6, "")`, and a dummy `int i;`. The key “API” is the preprocessor’s `__LINE__` macro expansion under manipulated line maps.

## Control Flow
When included by `location-overflow-test-pr116047.c`, this header first includes the second header, then emits a line-sensitive `static_assert`, then defines `i`. The assertion proves that nested includes and large base locations do not corrupt line accounting.

## Dependencies
It depends on `location-overflow-test-pr116047-2.h` and on the caller’s plugin flags from `location-overflow-test-pr116047.c`. There are no runtime or semantic dependencies beyond C23 `static_assert` support.

## Integration Points
The header participates in a preprocessing-only test. Its content is validated indirectly by a `scan-file` directive on the generated `.i` file from the top-level `.c` driver.

## Risks
The file is tiny but very sensitive to line-count changes: adding or removing blank lines would intentionally break the assertion and the scanned preprocessed output. It should therefore be treated as line-number test data rather than normal code.

## Test/Build Signals
The signal is successful preprocessing with `static_assert` expanded as `6 == 6` in the output. No standalone compilation or runtime behavior is expected.

