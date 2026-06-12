# Research: sources/gcc/gcc/limity.h

## Purpose
`limity.h` is the suffix fragment that closes the wrapper logic started in `limitx.h` when GCC synthesizes its `limits.h`.

## Important APIs/data structures
- Checks the inverse branch of `_GCC_LIMITS_H_`.
- Uses `_GCC_NEXT_LIMITS_H` to decide whether to recurse to the next `limits.h` in the include chain via `#include_next <limits.h>`.

## Control flow
The file closes the wrapper started by `limitx.h`:
1. Enter the `#else` branch when `_GCC_LIMITS_H_` was already defined.
2. Optionally include the next system `limits.h`.
3. End the wrapper conditional.

## Dependencies
- Depends on prior inclusion state established by `limitx.h`.
- Depends on compiler support for `#include_next` and on the include search path being arranged correctly.

## Integration points
- Forms the terminating half of GCC’s generated `limits.h` wrapper.
- Lets GCC fall through to the host’s real `limits.h` when the wrapper protocol says it should.

## Risks
- Like `limitx.h`, it is not meaningful in isolation; mispaired generation would break header structure.
- `#include_next` behavior is toolchain-sensitive and can be fragile in nonstandard include layouts.
- Macro misconfiguration can cause recursive inclusion or accidental suppression of the host header.

## Test/build signals
- No runtime signals exist; failures appear in preprocessing or bootstrap headers/tests.
- Successful exposure of expected limit macros across host configurations is the practical validation signal.
