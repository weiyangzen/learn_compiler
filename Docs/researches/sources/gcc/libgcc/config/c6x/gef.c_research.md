# Research: sources/gcc/libgcc/config/c6x/gef.c

## Purpose
This file implements `__c6xabi_gef`, the C6X ABI software floating-point helper for single-precision `>=` comparison.

## Important APIs/Data Structures
- Exported function: `CMPtype __c6xabi_gef(SFtype a, SFtype b)`.
- Soft-fp macros: `FP_DECL_EX`, `FP_DECL_S`, `FP_UNPACK_RAW_S`, `FP_CMP_S`, `FP_HANDLE_EXCEPTIONS`.

## Control Flow
The function unpacks both `float` operands, compares them with `FP_CMP_S(r, A, B, -2, 2)`, processes exceptions, and returns `r >= 0`. The comparison code from soft-fp is interpreted directly as an ordering relation.

## Dependencies
- Includes `<soft-fp/soft-fp.h>` and `<soft-fp/single.h>`.
- Depends on soft-fp comparison-code conventions for single precision.

## Integration Points
- Single-precision counterpart to `ged.c`.
- Participates in the C6X ABI comparison helper set exported under `__c6xabi_*`.

## Risks
- The correctness of `r >= 0` is tied to soft-fp’s compare-code semantics.
- Any divergence from the pattern used by the other comparison helpers risks inconsistent NaN or ordering behavior across precision variants.

## Test/Build Signals
- `single.h` inclusion and `FP_CMP_S` usage identify the precision class.
- Structural similarity with `ged.c` is a key sanity check for family consistency.
