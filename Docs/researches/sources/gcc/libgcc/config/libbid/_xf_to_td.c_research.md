# Research: sources/gcc/libgcc/config/libbid/_xf_to_td.c

## Purpose
This file exports `__bid_extendxftd`, which converts `XFtype` extended binary floating point to `_Decimal128` when XF mode is supported. It acts as the wide-decimal counterpart to the `_xf_to_sd.c` and `_xf_to_dd.c` wrappers.

## Important APIs/Data Structures
- `_Decimal128 __bid_extendxftd(XFtype x)`: public conversion helper under XF-mode builds.
- `union decimal128`: used to expose the BID128 result as `_Decimal128`.
- `__binary80_to_bid128`: external conversion routine.
- `__LIBGCC_HAS_XF_MODE__`: feature guard.

## Control Flow
The runtime path is linear: invoke `__binary80_to_bid128(x)`, store the resulting integer payload in `union decimal128`, and return the decimal form. If XF mode is not enabled, preprocessor elimination removes the symbol entirely.

## Dependencies
- Includes `bid_conf.h`, `bid_functions.h`, and `bid_gcc_intrinsics.h`.
- Depends on the target definitions of `XFtype` and `union decimal128` plus the BID128 converter.

## Integration Points
This helper is an ABI bridge between target extended-precision binary values and libbid's decimal128 encoding logic. It lets GCC-generated code depend on a stable libgcc symbol rather than inlining conversion logic.

## Risks
- Correct linkage depends on consistent XF-mode configuration across compilation units.
- All semantics for special values, rounding, and exponent range live in `__binary80_to_bid128`, leaving this wrapper intentionally opaque.

## Test/Build Signals
- `#ifdef __LIBGCC_HAS_XF_MODE__` is the main structural build signal.
- No local tests or assertions exist.
- Platform regression tests should verify that the symbol is present only on XF-enabled targets and that extended-float edge cases convert as expected.
