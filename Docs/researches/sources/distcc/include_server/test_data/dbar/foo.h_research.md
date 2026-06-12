# Research: sources/distcc/include_server/test_data/dbar/foo.h

## Purpose
Creates a short include chain from `dbar/foo.h` to `foo2.h` for search-path and relative-resolution tests.

## Important APIs/Data Structures
Contains a single directive: `#include "foo2.h"`.

## Control Flow
Any translation unit that reaches this header immediately dispatches to another header named `foo2.h`, leaving resolution to include-path ordering.

## Dependencies
Depends on some `foo2.h` being visible from the includer’s effective search context; in this test tree that commonly means `dfoo/foo2.h` through crafted path setups.

## Integration Points
This file participates in fixtures that intentionally blur directory boundaries, forcing the include server to model current-directory and search-list semantics carefully.

## Risks
The header name is generic, so incorrect search-order logic can resolve the wrong `foo2.h` silently.

## Test/Build Signals
Useful mainly when paired with a test harness that records which physical file satisfied the `foo2.h` include.
