# Research: sources/distcc/include_server/test_data/dfoo/foo.h

## Purpose
Tests ordinary quoted includes alongside an explicit parent-directory traversal include.

## Important APIs/Data Structures
- `#include "foo2.h"`
- `#include "../dbar/dbar1/bar.h"`

## Control Flow
The header first resolves a sibling `foo2.h`, then resolves a fixed relative path into the `dbar/dbar1` subtree.

## Dependencies
Depends on `dfoo/foo2.h` and `dbar/dbar1/bar.h`.

## Integration Points
This fixture is a realistic small graph for the include server’s path canonicalization, relative lookup, and duplicate suppression logic.

## Risks
A resolver that mishandles `..` components or current-directory precedence can either miss `bar.h` or produce unstable canonical paths.

## Test/Build Signals
A correct include closure should contain both `foo2.h` and `bar.h`, with the latter reached through the relative parent traversal.
