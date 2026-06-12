# Research: sources/gcc/libgcc/config/c6x/gtd.c

## Purpose
This file implements `__c6xabi_gtd`, the C6X ABI software floating-point helper for double-precision `>` comparison.

## Important APIs/Data Structures
- Exported function: `CMPtype __c6xabi_gtd(DFtype a, DFtype b)`.
- Soft-fp macros: `FP_DECL_EX`, `FP_DECL_D`, `FP_UNPACK_RAW_D`, `FP_CMP_D`, `FP_HANDLE_EXCEPTIONS`.

## Control Flow
The function unpacks both `double` inputs, computes an ordering code with `FP_CMP_D(r, A, B, -2, 2)`, handles exceptions, and returns `r > 0`. That final predicate selects the strictly-greater case from the compare code produced by soft-fp.

## Dependencies
- Includes `<soft-fp/soft-fp.h>` and `<soft-fp/double.h>`.
- Depends on soft-fp ordering conventions and exception handling.

## Integration Points
- Companion to `ged.c` and `led.c` in the double-precision ordered-comparison family.
- Exports the ABI-mandated `__c6xabi_*` symbol name.

## Risks
- Misunderstanding the compare-code convention would flip or broaden the predicate.
- Ordered comparison behavior for NaNs is inherited from soft-fp and should stay centralized there.

## Test/Build Signals
- The same `FP_CMP_D(..., -2, 2)` core plus a different final relational test is the main pattern signal for the comparison-helper family.
- Small body size means symbol name and final predicate are the highest-value review points.
