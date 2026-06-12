# Research: sources/gcc/libgcc/config/c6x/ged.c

## Purpose
This file implements `__c6xabi_ged`, the C6X ABI software floating-point helper for double-precision `>=` comparison.

## Important APIs/Data Structures
- Exported function: `CMPtype __c6xabi_ged(DFtype a, DFtype b)`.
- Soft-fp macros: `FP_DECL_EX`, `FP_DECL_D`, `FP_UNPACK_RAW_D`, `FP_CMP_D`, `FP_HANDLE_EXCEPTIONS`.

## Control Flow
The function unpacks both `double` operands into soft-fp form, invokes `FP_CMP_D(r, A, B, -2, 2)`, handles exceptions, and returns `r >= 0`. The compare macro yields an ordering code in `r`, and the final relational test maps that code to the desired `>=` predicate.

## Dependencies
- Includes `<soft-fp/soft-fp.h>` and `<soft-fp/double.h>`.
- Relies on soft-fp’s comparison-code convention for `FP_CMP_D`.

## Integration Points
- Part of the C6X ABI comparison family alongside `gtd.c`, `led.c`, and the single-precision variants.
- Uses the same `__c6xabi_*` naming pattern expected by the target ABI.

## Risks
- The meaning of the `FP_CMP_D` code values is implicit; edits must preserve the `r >= 0` interpretation for `>=`.
- NaN and exception semantics are intentionally delegated to soft-fp and should not be bypassed.

## Test/Build Signals
- The `-2, 2` parameters passed to `FP_CMP_D` are the main signal that this is an ordered comparison rather than equality.
- Consistency with the neighboring comparison files is an important family-level validation check.
