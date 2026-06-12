# Research: sources/distcc/include_server/test_data/dfoo/foo2.h

## Purpose
Supplies one valid macro definition plus one intentionally malformed include directive to test parser robustness.

## Important APIs/Data Structures
- Defines `dfoo_foo2_h`.
- Contains `#include ../dbar/foo.h`, which omits quotes or angle brackets and should not parse as a valid standard include.

## Control Flow
A parser should accept the macro definition and ignore or reject the malformed include line without fabricating a dependency.

## Dependencies
Nominally references `../dbar/foo.h`, but only as malformed syntax.

## Integration Points
This fixture helps distinguish token scanning from grammar-aware include extraction inside the include server.

## Risks
Naive regex-based include detection may incorrectly treat the invalid line as a dependency and pollute the include closure.

## Test/Build Signals
A correct parser reports `dfoo_foo2_h` as defined and does not add `dbar/foo.h` from the malformed directive.
