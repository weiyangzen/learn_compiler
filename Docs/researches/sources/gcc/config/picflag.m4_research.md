# Research: sources/gcc/config/picflag.m4

## Purpose
`picflag.m4` selects the appropriate position-independent code flag for host or target builds, encoding many GCC target-specific exceptions.

## Important APIs/Data Structures
The private dispatcher `_GCC_PICFLAG` drives public macros `GCC_PICFLAG` and `GCC_PICFLAG_FOR_TARGET`. It fills `PICFLAG` or `PICFLAG_FOR_TARGET` based on canonical triplets and optionally existing `CFLAGS`.

## Control Flow
The dispatcher case-matches the chosen triplet variable and assigns no flag, `-fpic`, `-fPIC`, or special combinations like `-fPIC -shared` for specific targets. It then checks whether the user already placed `-fpic` or `-fPIC` in the matching `CFLAGS` variable and preserves that explicit choice. Public wrappers only supply `host` or `target` after requiring canonicalization.

## Dependencies
The macros depend on `AC_CANONICAL_HOST` or `AC_CANONICAL_TARGET` and on stable GCC target naming conventions. No actual compiler probe validates the chosen flag.

## Integration Points
GCC sub-configures use these substitutions when building shared libraries or PIC-sensitive runtime objects, ensuring one central policy for many targets.

## Risks
The mapping is static and must be maintained as toolchains evolve. Because there is no compile validation, stale target cases can silently choose a suboptimal or unsupported PIC flag.

## Test/Build Signals
The resulting `PICFLAG` or `PICFLAG_FOR_TARGET` value is the main signal. Failures typically appear later as compiler warnings, unsupported-option errors, or shared-library link issues.
