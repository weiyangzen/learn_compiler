# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/location-overflow-test-pr120061-1.h

## Purpose
This header is part of the PR preprocessor/120061 overflow regression. It supplies the line-sensitive payload for a nested-include scenario under very large synthesized source locations.

## Important APIs/Data Structures
The file includes `location-overflow-test-pr120061-2.h` and defines `int i;`. Its semantics are driven by the top-level test’s later `static_assert(__LINE__ == 5, "")`, so the header’s line structure is the important asset rather than any data structure.

## Control Flow
When included by `location-overflow-test-pr120061.c`, this header first includes the second helper header and then contributes `int i;`. Control returns to the including `.c` file, which immediately checks `__LINE__`.

## Dependencies
It depends on `location-overflow-test-pr120061-2.h` and the surrounding preprocessing test harness. There are no standalone library dependencies.

## Integration Points
This header is a building block for a line-map regression and is validated indirectly through the top-level preprocessed output check. It is not intended for independent compilation.

## Risks
As with the PR116047 headers, any line-count change can invalidate the `__LINE__` expectation in the parent source. Its blank-line placement is therefore part of the test contract.

## Test/Build Signals
The only signal is that the parent test’s preprocessed output still makes `__LINE__ == 5` true after inclusion. The header itself has no direct assertions.

