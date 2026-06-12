# Research: sources/distcc/include_server/test_data/test_include_next/baz/x.h

## Purpose
Represents the `baz` layer in the `x.h` include-next chain. It verifies that once `x.h` is found in `baz`, resolution can continue to the next matching header rather than looping locally.

## Important APIs/Data Structures
- Marker line `Now in baz/x.h`.
- Directive `#include_next "x.h"`.

## Control Flow
After this header is opened, preprocessing emits the marker and requests the next `x.h` after the current `baz` directory in the search order.

## Dependencies
Depends on a later `x.h` candidate such as `biz/x.h`.
- Requires `include_next` support and a search path with multiple matches.

## Integration Points
Usually sits between `bar/x.h` and `biz/x.h` in the chain.
- Helps confirm that include-server bookkeeping preserves the current-directory position across chained includes.

## Risks
If the resolver canonicalizes by basename only, it can recurse into the same file or skip valid later candidates.
- Marker text is not a preprocessor comment, so token-aware tooling must tolerate freeform non-directive lines in fixture headers.

## Test/Build Signals
Compact, high-signal `include_next` regression artifact.
- Useful for tracing intermediate steps of the `x.h` search path.
