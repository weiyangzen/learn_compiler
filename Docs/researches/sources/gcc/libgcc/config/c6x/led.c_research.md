# Research: sources/gcc/libgcc/config/c6x/led.c

## Purpose
This file implements `__c6xabi_led`, the C6X ABI software floating-point helper for double-precision `<=` comparison.

## Important APIs/Data Structures
- Exported function: `CMPtype __c6xabi_led(DFtype a, DFtype b)`.
- Soft-fp macros: `FP_DECL_EX`, `FP_DECL_D`, `FP_UNPACK_RAW_D`, `FP_CMP_D`, `FP_HANDLE_EXCEPTIONS`.

## Control Flow
The function unpacks both `double` operands, computes an ordering code with `FP_CMP_D(r, A, B, 2, 2)`, handles exceptions, and returns `r <= 0`. The changed compare parameters and final predicate select the less-than-or-equal relation.

## Dependencies
- Includes `<soft-fp/soft-fp.h>` and `<soft-fp/double.h>`.
- Depends on soft-fp’s interpretation of `FP_CMP_D` result codes and exception state.

## Integration Points
- Double-precision `<=` member of the C6X comparison family, parallel to `lef.c` for single precision.
- Exported under the target ABI naming scheme.

## Risks
- Both the compare-macro parameters and the final `r <= 0` test matter; changing either can alter NaN or boundary semantics.
- Like the other helpers, it should keep all exception behavior in soft-fp rather than duplicating logic locally.

## Test/Build Signals
- The use of `FP_CMP_D(..., 2, 2)` distinguishes this file from the `>=` and `>` variants.
- Family-level consistency with `lef.c` and `ged.c` is the best local validation signal.
