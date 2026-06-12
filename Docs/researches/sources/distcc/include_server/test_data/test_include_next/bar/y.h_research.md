# Research: sources/distcc/include_server/test_data/test_include_next/bar/y.h

## Purpose
Provides the `bar`-layer `y.h` fixture for testing `#include_next` chains. It mirrors the `x.h` case but participates in a different include graph starting from `start_y.c`.

## Important APIs/Data Structures
- Marker line `Now bar/y.h`.
- Core directive `#include_next "y.h"`.

## Control Flow
After this header is found, preprocessing advances to the next `y.h` in the include path rather than reusing the current directory’s file.

## Dependencies
Depends on another `y.h` later in the search order, such as `foo/y.h` or `baz/y.h`.
- Requires correct `include_next` semantics from the parser and search logic.

## Integration Points
Participates in the `start_y.c` scenario together with `foo/y.h` and `baz/y.h`.
- Complements `bar/x.h` to cover multiple filenames under the same directory-layer behavior.

## Risks
The directive is sensitive to search stack state, so standalone interpretation is misleading without the harness include path.
- Incorrect caching by basename alone could conflate the `x.h` and `y.h` chains.

## Test/Build Signals
Minimal but strong test fixture for header-search ordering.
- Its marker text makes the traversal path inspectable in preprocessed output or logs.
