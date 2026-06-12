# Research: sources/gcc/gcc/m2/pge-boot/GSArgs.h

## Purpose
This header declares a string-oriented interface for command-line argument access in the bootstrap runtime.

## Important APIs/data structures
- `SArgs_GetArg(DynamicStrings_String *s, unsigned int n)` returns the `n`th argument as a newly produced dynamic string and reports success as `bool`.
- `SArgs_Narg()` returns the number of available command-line arguments.

## Control flow
The documented contract is lookup-based: callers ask how many arguments exist and then fetch individual arguments by index. On failure, `GetArg` returns `false` and sets the output string to `NIL`.

## Dependencies
- `GDynamicStrings.h`
- `stdbool.h`

## Integration points
- Command-line driven bootstrap tools can use this API instead of handling raw `argv`.
- Modules already using `DynamicStrings` can stay in that representation instead of copying from C strings repeatedly.

## Risks
- Only the interface is present in the requested subset, so implementation details such as ownership, indexing base, and out-of-range behavior beyond the documented success flag are not visible here.
- Returning results through an out-parameter plus boolean requires callers to honor both values consistently.

## Test/build signals
- Because this file is declaration-only in the subset, build validation here is mainly ABI-level: inclusion correctness, `DynamicStrings` coupling, and expected signatures.
- The comment contract is specific enough that implementation tests elsewhere should verify `NIL` on failure and accurate `Narg` counts.
