# Research: sources/gcc/gcc/config/vxworks/_yvals-wrapper.h

## Purpose
This header is a generic wrapper for standard-library headers that need VxWorks `yvals` setup in C++ mode. It ensures `_yvals.h` is included first on VxWorks 7+ C++ builds, then forwards to the real system header identified by `__HEADER_TO_WRAP`.

## Important APIs/data structures
- `__HEADER_TO_WRAP`: caller-provided macro naming the system header to re-include.
- `_VXWORKS_MAJOR_GE(7)`: version gate imported from `_vxworks-versions.h`.
- `#pragma push_macro("__cplusplus")` / `#pragma pop_macro("__cplusplus")`: preserves and temporarily undefines the language macro while including the next header.

## Control flow
The wrapper first includes `_vxworks-versions.h`. If the target is VxWorks 7 or newer and compiling as C++, it includes `_yvals.h`, temporarily undefines `__cplusplus`, and then `#include_next`s the wrapped header. Otherwise it simply `#include_next`s the wrapped header.

## Dependencies
It depends on `_vxworks-versions.h`, `_yvals.h`, and on the caller setting `__HEADER_TO_WRAP`. It also relies on `#include_next` semantics and pragma support.

## Integration points
Thin wrappers such as `complex.h`, `inttypes.h`, and `math.h` define `__HEADER_TO_WRAP` and include this file. The temporary `__cplusplus` manipulation is part of GCC’s compatibility strategy with VxWorks’ Dinkumware-based headers.

## Risks
Manipulating `__cplusplus` is inherently delicate. If the wrapped header starts depending on the exact value of `__cplusplus` during parsing, this workaround could hide required C++ declarations. It is also tightly coupled to current VxWorks 7 header behavior.

## Test/build signals
C++ compile tests that include wrapped standard headers on VxWorks 7 are the key signal, especially cases that previously failed due to `yvals.h` ordering. Preprocessor-only tests can also confirm the version gate and `include_next` path.
