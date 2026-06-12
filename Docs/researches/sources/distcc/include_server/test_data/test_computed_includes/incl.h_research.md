# Research: sources/distcc/include_server/test_data/test_computed_includes/incl.h

## Purpose
Defines the baseline message macro for the computed-include example program. It is the target selected when `src.c` sets `INCL` to `"incl.h"`.

## Important APIs/Data Structures
- Defines `MSG` as `"hello"`.
- No functions, types, or guards are present because the fixture is focused on macro substitution, not production header hygiene.

## Control Flow
No local control flow exists. During preprocessing, this header defines `MSG`, and later the including translation unit prints that value from `main`.

## Dependencies
Pulled in transitively through `helper.c` after `src.c` expands `#include INCL`.
- Has no dependencies of its own.

## Integration Points
Paired with `helper.c` and `src.c` as one branch of the computed-include example.
- Contrasts with `inclA.h`, which defines a different message for the alternate translation unit.

## Risks
Lack of include guards is acceptable for the fixture but would be risky in real headers.
- Because the header only defines a macro, failures are mostly observable through changed program output rather than compile errors.

## Test/Build Signals
Directly supports a runnable output check: successful inclusion causes the sample program to print `hello`.
- The minimal body makes it a clean signal for computed-include resolution.
