# Research: sources/gcc/gcc/config/vxworks/inttypes.h

## Purpose
This wrapper redirects `<inttypes.h>` through `_yvals-wrapper.h` so VxWorks C++ builds get required `yvals` preprocessing without changing the underlying system header.

## Important APIs/data structures
- Include guard `__GCC_INTTYPES_H`.
- `__HEADER_TO_WRAP <inttypes.h>`.

## Control flow
The file simply defines the wrapped-header macro and includes `_yvals-wrapper.h`, delegating all version and language branching to that shared wrapper.

## Dependencies
It depends on `_yvals-wrapper.h` plus the system `<inttypes.h>` implementation.

## Integration points
It is selected from GCC’s include-fixed/interposition paths when VxWorks targets include `<inttypes.h>`. The wrapper helps reconcile the system header stack with GCC/libstdc++ expectations.

## Risks
As with the other one-line wrappers, the main risks are include-order drift and changes in VxWorks header requirements that are not reflected in `_yvals-wrapper.h`.

## Test/build signals
Compile-only tests around `<inttypes.h>` in both C and C++ modes on VxWorks are appropriate. C++ header-inclusion regressions are the main failure mode this wrapper guards against.
