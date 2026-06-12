# Research: sources/gcc/libgcc/config/c6x/eqd.c

## Purpose
This file implements the C6X ABI helper `__c6xabi_eqd`, a software floating-point comparison routine for double-precision equality.

## Important APIs/Data Structures
- Exported function: `CMPtype __c6xabi_eqd(DFtype a, DFtype b)`.
- Soft-fp macros: `FP_DECL_EX`, `FP_DECL_D`, `FP_UNPACK_RAW_D`, `FP_CMP_EQ_D`, `FP_HANDLE_EXCEPTIONS`.

## Control Flow
The function declares soft-fp exception state and unpacked operands, unpacks both raw `double` inputs into soft-fp internal form, performs an equality comparison with `FP_CMP_EQ_D(..., 1)`, handles any floating-point exceptions, and returns `!r`. The inverted return means the soft-fp comparison result convention is opposite to the final ABI boolean expected here.

## Dependencies
- Includes `<soft-fp/soft-fp.h>` and `<soft-fp/double.h>`.
- Depends on soft-fp’s `CMPtype`, `DFtype`, unpack, compare, and exception macros.

## Integration Points
- Exports a `__c6xabi_*` symbol consistent with the C6X ABI naming scheme.
- Serves as the double-precision equality counterpart to the single-precision `eqf.c`.

## Risks
- The final `return !r;` is easy to misread; changing it to `return r;` would invert equality semantics.
- Correct NaN/exception behavior is delegated entirely to soft-fp macros, so local edits should not bypass them.

## Test/Build Signals
- The use of `soft-fp` headers is the key build signal that this is a software-emulated comparison.
- The function body is intentionally tiny and macro-driven, so ABI naming and return convention are the main things to validate.
