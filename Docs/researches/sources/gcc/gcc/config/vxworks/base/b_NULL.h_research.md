# Research: sources/gcc/gcc/config/vxworks/base/b_NULL.h

## Purpose
This wrapper fixes problematic VxWorks `NULL` definitions for pre-C++11 modes by overriding the system header’s `NULL` with GCC’s own `stddef.h` definition, while still allowing the system header to perform any other side effects it carries.

## Important APIs/data structures
- `#undef NULL`: clears any previous definition before including the system header.
- `#include_next <base/b_NULL.h>`: imports the original VxWorks header.
- `__need_NULL` plus `#include <stddef.h>`: requests just GCC’s `NULL` definition.

## Control flow
The wrapper undefines `NULL`, includes the underlying VxWorks header, then requests a fresh `NULL` definition from GCC’s `stddef.h`. There is no conditional logic because the compatibility issue is treated as unconditional for this wrapper.

## Dependencies
It depends on `include_next` behavior and GCC’s `stddef.h` honoring `__need_NULL`. The implementation assumes the VxWorks header may define `NULL` without first undefining it.

## Integration points
This file sits in the VxWorks header interposition layer and is used whenever the wrapped `base/b_NULL.h` would otherwise be selected from the include path. It complements the `_yvals` wrappers by addressing a separate libc/C++ compatibility problem.

## Risks
The main risk is divergence if the system header begins to rely on its exact `NULL` spelling in later declarations or macros. Because the wrapper intentionally preserves the system header’s non-`NULL` side effects, that risk is limited but not eliminated.

## Test/build signals
Pre-C++11 compile tests that include headers transitively reaching `base/b_NULL.h` are the best signal. Successful parsing without `NULL` overload-resolution problems indicates the wrapper is doing its job.
