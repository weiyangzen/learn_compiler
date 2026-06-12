# Research: sources/distcc/include_server/test_data/include_include_next_foo.h

## Purpose
Adds an indirection layer before `include_next` handling by including `include_next_foo.h`.

## Important APIs/Data Structures
Contains a single quoted include: `#include "include_next_foo.h"`.

## Control Flow
Resolution first locates this wrapper, then the wrapped header is expected to perform `#include_next <foo.h>`.

## Dependencies
Depends on `include_next_foo.h`, commonly resolved to `dfoo/include_next_foo.h` in the test tree.

## Integration Points
This fixture verifies that wrapper headers do not break later `include_next` search-state handling.

## Risks
Resolvers that forget the current include-search context after the wrapper include can mishandle the downstream `include_next`.

## Test/Build Signals
Useful when combined with include-path assertions across multiple `foo.h` candidates.
