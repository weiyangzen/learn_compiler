# Research: sources/gcc/gcc/gsyslimits.h

## Purpose
This file is a thin wrapper that includes the system's native `limits.h` using `#include_next`, while coordinating with GCC's own `limits.h` recursion rules and suppressing pedantic warnings around the nonstandard include directive.

## Important APIs/Data Structures
- Defines `_GCC_NEXT_LIMITS_H` before inclusion so GCC's own wrapper logic knows recursive inclusion is intentional.
- Uses `#pragma GCC diagnostic push/ignored/pop` around `#include_next <limits.h>`.
- Undefines `_GCC_NEXT_LIMITS_H` afterward.

## Control Flow
Preprocessor control only:
1. Mark that the next `limits.h` should be taken from the system layer.
2. Suppress `-Wpedantic` for `#include_next`.
3. Include the next `limits.h` in the include search chain.
4. Restore diagnostics and clear the recursion marker.

## Dependencies
- Depends on GCC preprocessor support for `#include_next` and `#pragma GCC diagnostic`.
- Intended to be installed or substituted by GCC's fixincludes machinery as noted in the file comment.

## Integration Points
- Sits in GCC's layered header strategy around standard library/system headers.
- Used when GCC's own `limits.h` needs to delegate to the platform header without looping back into itself.

## Risks
- Tiny but environment-sensitive: mistakes here can cause recursive include failures or broken system limit visibility across the toolchain.
- Because it lives in the header-wrapper path, build and installation tooling matter as much as source correctness.

## Test/Build Signals
- No direct tests in the file.
- Successful preprocessing and correctness of installed headers are the main validation signals; issues typically show up as widespread build failures rather than targeted test regressions.
