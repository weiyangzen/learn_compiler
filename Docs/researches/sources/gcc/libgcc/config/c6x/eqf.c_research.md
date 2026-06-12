# Research: sources/gcc/libgcc/config/c6x/eqf.c

## Purpose
This file implements the C6X ABI helper `__c6xabi_eqf`, a software floating-point comparison routine for single-precision equality.

## Important APIs/Data Structures
- Exported function: `CMPtype __c6xabi_eqf(SFtype a, SFtype b)`.
- Soft-fp macros: `FP_DECL_EX`, `FP_DECL_S`, `FP_UNPACK_RAW_S`, `FP_CMP_EQ_S`, `FP_HANDLE_EXCEPTIONS`.

## Control Flow
The function declares soft-fp state, unpacks both raw `float` inputs, performs equality comparison through `FP_CMP_EQ_S(..., 1)`, handles exceptions, and returns `!r`. As in the double-precision variant, the final inversion adapts soft-fp’s comparison result to the ABI helper’s boolean convention.

## Dependencies
- Includes `<soft-fp/soft-fp.h>` and `<soft-fp/single.h>`.
- Depends on soft-fp’s single-precision internal representation and comparison macros.

## Integration Points
- Single-precision counterpart to `eqd.c`.
- Exports a `__c6xabi_*` helper expected by C6X ABI consumers.

## Risks
- The `!r` return convention is non-obvious and easy to break in refactoring.
- Exception behavior and NaN handling are entirely mediated by soft-fp macros, so any attempt to “simplify” the code could regress standards behavior.

## Test/Build Signals
- Inclusion of `single.h` rather than `double.h` distinguishes it from the double variant.
- The nearly isomorphic structure with `eqd.c` is itself a consistency signal for the C6X comparison-helper family.
