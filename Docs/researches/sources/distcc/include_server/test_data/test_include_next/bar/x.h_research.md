# Research: sources/distcc/include_server/test_data/test_include_next/bar/x.h

## Purpose
Exercises `#include_next` resolution for header `x.h` from the `bar` directory layer. It helps validate that the resolver skips the current include directory and continues with the next candidate on the search path.

## Important APIs/Data Structures
- Contains a marker line `Now bar/x.h`.
- Uses `#include_next "x.h"` as the core directive under test.

## Control Flow
When this header is included, preprocessing emits its marker tokens and then requests the next `x.h` after the current directory in the active search sequence.

## Dependencies
Depends on another `x.h` later in the include search order, typically `baz/x.h` or `biz/x.h` depending on harness configuration.
- Relies on compiler or include-server support for `include_next`.

## Integration Points
Works with `baz/start_x.c`, `baz/x.h`, `biz/x.h`, and `foo/x.h` to form a multi-step include-next chain.

## Risks
`include_next` semantics depend on the active directory stack, so reproducing failures requires the same include path order as the harness.
- Marker text before the directive also stresses parsers that assume headers begin immediately with preprocessing directives.

## Test/Build Signals
Strong targeted regression fixture for `include_next`.
- The plain-text marker helps identify which stage of the search chain was entered.
