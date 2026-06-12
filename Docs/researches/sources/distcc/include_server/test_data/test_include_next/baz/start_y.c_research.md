# Research: sources/distcc/include_server/test_data/test_include_next/baz/start_y.c

## Purpose
Begins the `y.h` include-next scenario from within directory `baz`. It provides a contrasting entrypoint that starts by directly naming a relative header path rather than relying on immediate same-directory lookup.

## Important APIs/Data Structures
- Marker text `Now baz/start_y.h`.
- Includes `../foo/y.h`.

## Control Flow
Preprocessing enters `foo/y.h` explicitly via a relative path. From there, `#include_next "y.h"` and later headers continue resolution through the configured include directories.

## Dependencies
Depends on `sources/distcc/include_server/test_data/test_include_next/foo/y.h` and any later `y.h` candidates reachable via `include_next`.
- No runtime dependencies.

## Integration Points
Provides a second style of chain entry, useful for verifying that `include_next` uses the current include directory context even when the first header was reached by relative path.

## Risks
Relative includes combined with later `include_next` directives can expose bugs in how the active search origin is recorded.
- The file is intentionally not a full program, so build systems expecting `main` would misclassify it.

## Test/Build Signals
Focused regression fixture for mixed relative-include plus include-next semantics.
- Marker text helps distinguish this path from the `start_x.c` scenario.
