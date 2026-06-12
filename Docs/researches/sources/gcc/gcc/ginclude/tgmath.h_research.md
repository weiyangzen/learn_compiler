# Research: sources/gcc/gcc/ginclude/tgmath.h

## Purpose
This header implements the C type-generic math interface `<tgmath.h>`. It lets callers use math function names like `sin`, `pow`, and `fabs` with real or complex operands while GCC dispatches to the correct typed builtin or library function.

## Important APIs/Data Structures
- Internal macro families: `__TGMATH_CPLX`, `__TGMATH_CPLX_2`, `__TGMATH_REAL`, `__TGMATH_REAL_2`, `__TGMATH_REAL_3`, `__TGMATH_CPLX_ONLY`.
- Public type-generic macro redefinitions for functions from `<math.h>` and `<complex.h>`, such as `acos`, `pow`, `fabs`, `atan2`, `fma`, `nextafter`, `carg`, `conj`, and `creal`.
- Builtin dispatch mechanism: `__builtin_tgmath`.

## Control Flow
The header first includes `<math.h>` and, in C mode, `<complex.h>`. It then redefines a standard set of function names as macros that call `__builtin_tgmath` with the float, double, long double, and complex variants. Dispatch is thus compile-time overload selection rather than runtime branching.

## Dependencies
It depends on the system or compiler-provided `<math.h>`, `<complex.h>`, and GCC's `__builtin_tgmath`. The interface is disabled in C++ mode.

## Integration Points
This header is an installed standard header that integrates compiler overload selection with the library's typed math entry points. It relies on the exact function naming conventions of the C and complex math libraries.

## Risks
Because the macros replace ordinary function names, they can interact poorly with function pointers, user identifiers, or unusual declarations. Correctness also depends on `__builtin_tgmath` understanding the available function families and the included math headers exposing the expected variants.

## Test/Build Signals
Compile tests should cover real and complex argument combinations, multiple arities, and C-only visibility. Runtime tests matter for verifying the selected function variant produces the correct semantics, especially around complex overloads.
