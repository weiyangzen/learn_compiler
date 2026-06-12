# Research: sources/gcc/gcc/config/vxworks/setjmp.h

## Purpose
This wrapper handles `setjmp.h` as a special case: it needs VxWorks `yvals` setup, but unlike other wrapped headers it must preserve the compiler’s perception that the translation unit is C++ while including the system header.

## Important APIs/data structures
- Include guard `__GCC_SETJMP_H`.
- Direct include of `_yvals.h`.
- `#include_next <setjmp.h>` to forward to the system implementation.

## Control flow
The wrapper unconditionally includes `_yvals.h` and then includes the next `setjmp.h`. The comment explains why it avoids `_yvals-wrapper.h`: `setjmp.h` already manages some of `yvals`’ concerns and must still see `__cplusplus`.

## Dependencies
It depends on `_yvals.h`, `include_next`, and the system `setjmp.h` implementation. The design assumes VxWorks `setjmp.h` behaves correctly when `yvals.h` was pre-included without hiding C++ mode.

## Integration points
This is part of the fixed-header compatibility layer and is the main exception to the generic `_yvals-wrapper.h` pattern. It protects namespace handling for C++ code using `setjmp`.

## Risks
The workaround is more specialized than the generic wrapper, so it could regress if VxWorks `setjmp.h` changes its own `yvals` relationship. Because it keeps `__cplusplus` intact, it is also more exposed to C++ parsing quirks in the system header.

## Test/build signals
C++ compile tests that include `<setjmp.h>` and use `jmp_buf`/`setjmp` are the most relevant signal. Regressions would likely appear as namespace or declaration mismatches.
