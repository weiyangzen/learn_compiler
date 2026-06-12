# Research: sources/gcc/gcc/config/vxworks/complex.h

## Purpose
This is a minimal wrapper that routes inclusion of `<complex.h>` through `_yvals-wrapper.h` so VxWorks `yvals` setup happens first when needed.

## Important APIs/data structures
- Include guard `__GCC_COMPLEX_H`.
- `#define __HEADER_TO_WRAP <complex.h>`: tells `_yvals-wrapper.h` which real header to forward to.

## Control flow
The file defines `__HEADER_TO_WRAP` and then includes `_yvals-wrapper.h`, which performs the real conditional logic. No additional local control flow exists.

## Dependencies
It depends entirely on `_yvals-wrapper.h` and the underlying system `<complex.h>`.

## Integration points
This wrapper is part of GCC’s VxWorks standard-header interposition set. It ensures C++ mode sees the same compatibility handling as other wrapped standard headers.

## Risks
The file is intentionally thin, so its risk is mostly inherited from `_yvals-wrapper.h`. Breakage would usually come from wrapped-header naming or include-path issues.

## Test/build signals
Compile tests that include `<complex.h>` on VxWorks C++ targets verify the wrapper chain. Successful preprocessing and namespace correctness are the useful signals.
