# Research: sources/distcc/include_server/test_data/test_include_next/baz/y.h

## Purpose
Provides the terminal or near-terminal `y.h` layer that wraps an ordinary `#include y.h` inside an include guard. It complements the more direct `include_next` fixtures by checking that the resolver handles a mixed chain correctly.

## Important APIs/Data Structures
- Guard macro `baz_y_h`.
- Ordinary include directive `#include y.h` inside the guard.
- Marker line `Now baz/y.h`.

## Control Flow
On first inclusion, the guard macro is defined and preprocessing continues with `#include y.h`. On subsequent inclusion attempts, the guard suppresses re-entry.

## Dependencies
Depends on some `y.h` visible from the active search context after this file is opened.
- Interacts with `bar/y.h` and `foo/y.h` in the larger chain.

## Integration Points
Adds include-guard behavior to the include-next fixture family.
- Useful for ensuring the include server distinguishes ordinary `include` semantics from `include_next` semantics while still maintaining the same search context.

## Risks
Because the nested directive is `#include y.h` without quotes or angle brackets, parser robustness matters; simplistic tokenizers may mishandle it.
- Guarded re-entry can mask incorrect dependency duplication if tests only look at final output.

## Test/Build Signals
Provides a slightly richer header-search fixture than the single-directive cases.
- Its guard makes it useful for checking both first-include and repeat-include behavior.
