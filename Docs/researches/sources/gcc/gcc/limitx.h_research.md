# Research: sources/gcc/gcc/limitx.h

## Purpose
`limitx.h` is the prologue fragment GCC prepends when constructing its wrapped `limits.h`. It ensures GCC can interpose its own limits-header logic while still delegating to system limits machinery.

## Important APIs/data structures
- `_GCC_LIMITS_H_` is the wrapper guard used across `limitx.h` and `limity.h`.
- `_LIBC_LIMITS_H_` is consulted to avoid re-including system pieces unnecessarily.
- `#include "syslimits.h"` is the key dependency used to pull in the local GCC shim for system limits handling.

## Control flow
The control flow is purely preprocessor-driven:
1. Start the `_GCC_LIMITS_H_` wrapper guard.
2. If `_LIBC_LIMITS_H_` is not already active, include the local `syslimits.h`.
3. Leave the conditional open so `limity.h` can terminate it later.

## Dependencies
- Depends on GCC’s generated/header-composition process that concatenates this file with `limity.h`.
- Depends on `syslimits.h` existing in the same directory and being found via quoted include semantics.

## Integration points
- Participates in GCC’s installed `limits.h` wrapper strategy rather than standing alone.
- Works with `limity.h` as the matching suffix fragment.
- Bridges GCC runtime headers with the host system’s limits definitions.

## Risks
- The file is highly order-sensitive: it only makes sense when paired correctly with `limity.h`.
- Preprocessor macro collisions or unexpected libc header conventions can change behavior silently.
- Because it relies on include-path behavior, packaging or install-layout mistakes can redirect `syslimits.h` resolution.

## Test/build signals
- There is no runtime behavior; correctness shows up as successful preprocessing/compilation of translation units including `limits.h`.
- Header wrapper bugs tend to surface as missing limit macros, recursive include problems, or host-header conflicts during bootstrap.
