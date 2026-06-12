# Research: sources/gcc/libgcc/config/rs6000/quad-float128.h

## Purpose
Defines the central type-selection, prototype, and conversion-macro layer for PowerPC IEEE-128 support, including software, hardware, ifunc, and IBM128 interop APIs.

## Important APIs/data structures
- Selects `TFtype`/`TCtype` as either IEEE `long double` or `_Float128`.
- Defines PowerPC integer typedefs `SItype_ppc`, `DItype_ppc`, `USItype_ppc`, `UDItype_ppc`, and on PPC64 `TItype_ppc`/`UTItype_ppc`.
- Declares the full family of `_sw`, `_hw`, and ifunc-dispatched float128 entry points.
- Provides `CVT_FLOAT128_TO_IBM128` and `CVT_IBM128_TO_FLOAT128` macros.

## Control flow
- No runtime flow in the header itself; it governs compile-time type identity, target pragmas, symbol declarations, and conversion macro expansion.

## Dependencies
- Includes `<quad.h>` and may force `#pragma GCC target("vsx,float128")`.

## Integration points
- Shared by nearly every rs6000 float128 source in this work item, and it is the ABI contract tying compiler builtin expectations to library symbol types.

## Risks
- This header is a major integration hinge: a wrong choice between `_Float128` and `long double` would break complex builtins, ifunc declarations, and conversion ABI compatibility.
- The IBM128 conversion macros are critical to interoperability with `ibm-ldouble.c`.

## Test/build signals
- Build should validate all float128 translation units under both IEEE-long-double and `_Float128` configurations.
- Runtime coverage should include arithmetic, comparison, complex, and IBM128 conversion paths.

