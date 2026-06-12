# Research: sources/distcc/include_server/test_data/test_computed_includes/src.c

## Purpose
Implements a minimal runnable program that demonstrates computed includes selecting `incl.h`. It is useful because the test does not stop at preprocessing; it also makes the chosen header visible at runtime.

## Important APIs/Data Structures
- Defines `INCL` as `"incl.h"`.
- Includes `helper.c`, which expands `#include INCL`.
- Defines `main()` that prints `MSG` followed by a newline using `printf`.

## Control Flow
Preprocessing sets `INCL`, includes `helper.c`, and therefore pulls in `incl.h`, which defines `MSG`. At runtime, `main` prints the resulting message and returns `0`.

## Dependencies
Depends on `helper.c` and transitively `incl.h`.
- Includes `<stdio.h>` for `printf`.

## Integration Points
Connects preprocessor behavior to an executable C program, making include selection observable beyond dependency graphs.
- Serves as the baseline variant alongside `srcA.c`.

## Risks
Because it includes a `.c` file, build systems or analyzers that assume strict translation-unit boundaries may flag it as unusual.
- The correctness signal is output text, so silent misresolution can look like a functional change rather than a preprocessing failure.

## Test/Build Signals
Builds into a trivial binary whose output should be `hello`.
- Useful as a smoke test that computed includes, macro propagation, and ordinary compilation all cooperate.
