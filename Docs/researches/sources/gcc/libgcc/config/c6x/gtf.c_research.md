# Research: sources/gcc/libgcc/config/c6x/gtf.c

## Purpose
This file implements `__c6xabi_gtf`, the C6X ABI software floating-point helper for single-precision `>` comparison.

## Important APIs/Data Structures
- Exported function: `CMPtype __c6xabi_gtf(SFtype a, SFtype b)`.
- Soft-fp macros: `FP_DECL_EX`, `FP_DECL_S`, `FP_UNPACK_RAW_S`, `FP_CMP_S`, `FP_HANDLE_EXCEPTIONS`.

## Control Flow
The function unpacks raw `float` operands into soft-fp form, evaluates `FP_CMP_S(r, A, B, -2, 2)`, handles exceptions, and returns `r > 0`. The final predicate extracts the strictly-greater case from soft-fp’s ordering result.

## Dependencies
- Includes `<soft-fp/soft-fp.h>` and `<soft-fp/single.h>`.
- Relies on single-precision soft-fp compare semantics and exception handling.

## Integration Points
- Single-precision partner to `gtd.c`.
- Part of the C6X ABI comparison-runtime surface.

## Risks
- The file is small enough that the main risk is semantic drift in the final predicate.
- Any manual replacement of soft-fp comparison logic could change NaN handling unexpectedly.

## Test/Build Signals
- Uses the standard comparison-helper pattern shared across the C6X files, aiding cross-checks.
- The `__c6xabi_gtf` export name and `single.h` include are the main identity signals.
