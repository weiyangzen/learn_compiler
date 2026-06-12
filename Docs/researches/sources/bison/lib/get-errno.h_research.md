# Research: sources/bison/lib/get-errno.h

## Purpose
This header declares the namespace-clean `errno` accessors used by Bison's internal library. Its purpose is to let callers manipulate `errno` without including `<errno.h>` and potentially importing conflicting macros.

## Important APIs/Data Structures
Its entire API surface is the pair of function declarations `get_errno(void)` and `set_errno(int)`. There are no structs, enums, or macros beyond the function signatures.

## Control Flow
There is no runtime control flow in the header; it exists solely to publish the wrapper interface implemented in `get-errno.c`.

## Dependencies
It depends only on the C type system and the corresponding implementation file. Callers depend on it when they want `errno` access without direct `<errno.h>` inclusion.

## Integration Points
This header integrates with `get-errno.c` and with `lib/local.mk`, which adds both files to `libbison.a`. Any internal source choosing namespace isolation over direct `errno` inclusion would include this header.

## Risks
The risk is mainly discoverability: because the interface is so small, maintainers may bypass it and include `<errno.h>` directly unless the collision rationale is remembered. The header itself is otherwise low risk.

## Test/Build Signals
The build signal is successful compilation and linkage alongside `get-errno.c` inside the internal library. There are no tests or generated outputs tied specifically to this header.
