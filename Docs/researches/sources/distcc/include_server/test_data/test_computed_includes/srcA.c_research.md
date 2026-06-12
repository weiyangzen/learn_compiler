# Research: sources/distcc/include_server/test_data/test_computed_includes/srcA.c

## Purpose
Provides the alternate runnable computed-include example that selects `inclA.h`. It validates that a different translation-unit macro environment produces a different dependency edge and a different runtime result.

## Important APIs/Data Structures
- Defines `INCL` as `"inclA.h"`.
- Includes `helper.c` to trigger `#include INCL`.
- Defines `main()` that prints macro `MSG`.

## Control Flow
The preprocessor expands `INCL` to `"inclA.h"` inside `helper.c`, causing `MSG` to be defined as `"hello A"`. `main` prints that value and exits successfully.

## Dependencies
Depends on `helper.c`, `inclA.h`, and `<stdio.h>`.
- Shares the same helper include fragment as `src.c` but with a different macro binding.

## Integration Points
Forms the paired comparison case for `src.c`.
- Helps exercise include-server caching correctness across translation units that include the same helper file under different macro definitions.

## Risks
Caching or memoization keyed only by included filename can mis-handle this case and incorrectly reuse the `src.c` dependency set.
- Like `src.c`, inclusion of a `.c` helper can confuse simplistic tooling.

## Test/Build Signals
Expected runtime output is `hello A`.
- The contrasting output against `src.c` is a strong end-to-end signal for computed-include correctness.
