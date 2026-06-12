# Research: sources/gcc/libgcc/config/c6x/lef.c

## Purpose
This file implements `__c6xabi_lef`, the C6X ABI software floating-point helper for single-precision `<=` comparison.

## Important APIs/Data Structures
- Exported function: `CMPtype __c6xabi_lef(SFtype a, SFtype b)`.
- Soft-fp macros: `FP_DECL_EX`, `FP_DECL_S`, `FP_UNPACK_RAW_S`, `FP_CMP_S`, `FP_HANDLE_EXCEPTIONS`.

## Control Flow
The function unpacks both `float` operands, evaluates `FP_CMP_S(r, A, B, 2, 2)`, handles any soft-fp exceptions, and returns `r <= 0`. This maps the soft-fp ordering code to the desired less-than-or-equal predicate.

## Dependencies
- Includes `<soft-fp/soft-fp.h>` and `<soft-fp/single.h>`.
- Depends on soft-fp’s comparison-code and exception conventions.

## Integration Points
- Single-precision counterpart to `led.c`.
- Exports the `__c6xabi_*` symbol expected by the C6000 ELF ABI.

## Risks
- The small function body hides important semantics in the macro arguments and final predicate.
- As with the rest of the family, edits should preserve centralized soft-fp NaN and exception handling.

## Test/Build Signals
- The file follows the same soft-fp template as the other C6X comparison helpers, making family-wide comparison a useful review method.
- `single.h` and the exported `__c6xabi_lef` name are the main identity markers.
