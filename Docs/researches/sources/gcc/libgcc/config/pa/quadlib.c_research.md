# Research: sources/gcc/libgcc/config/pa/quadlib.c

## Purpose
This file provides PA/HP-UX long-double (`TFmode`) helper wrappers around HP’s quad-precision runtime entry points. It translates GCC/libgcc comparison and conversion needs into the C library’s `_U_Qf*` ABI.

## Important APIs/Data Structures
- Comparison wrappers: `_U_Qfeq`, `_U_Qfne`, `_U_Qfgt`, `_U_Qfge`, `_U_Qflt`, `_U_Qfle`, `_U_Qfltgt`, `_U_Qfunle`, `_U_Qfunlt`, `_U_Qfunge`, `_U_Qfungt`, `_U_Qfuneq`, `_U_Qfunord`, `_U_Qford`, `_U_Qfcomp`.
- Bitmask constants for `_U_Qfcmp`: `QCMP_INV`, `QCMP_UNORD`, `QCMP_EQ`, `QCMP_LT`, `QCMP_GT`.
- Sign utilities: `_U_Qfneg`, `_U_Qfcopysign`.
- Conversion wrappers for missing unsigned support: `_U_Qfcnvfxt_quad_to_usgl`, `_U_Qfcnvxf_usgl_to_quad`, `_U_Qfcnvfxt_quad_to_udbl`, `_U_Qfcnvxf_udbl_to_quad`.
- `quad_type` union used to reinterpret HP quad conversion results.

## Control Flow
- Most compare functions are thin wrappers that call `_U_Qfcmp(a, b, mask)` and reduce its nonzero/zero result to a C boolean.
- `_U_Qfcomp` first tests equality, then distinguishes greater from less/unordered using another `_U_Qfcmp` mask.
- `_U_Qfneg` and `_U_Qfcopysign` mutate the sign bit by reinterpreting the first 32-bit word of the long double.
- Unsigned conversions are synthesized by routing through signed HP library conversions and explicit casts or union packing.
- On LP64, `__U_Qfcnvfxt_quad_to_sgl` compensates for an HP runtime quirk where the integer return lands in the upper 32 bits.

## Dependencies
- Depends on HP-UX quad-precision runtime routines such as `_U_Qfcmp`, `_U_Qfcnvfxt_quad_to_sgl`, `_U_Qfcnvfxt_quad_to_quad`, and `_U_Qfcnvxf_quad_to_quad`.
- Assumes the PA/HP long-double in-memory layout used by the unions.
- Conditional behavior for `__LP64__`.

## Integration Points
- Used by libgcc or generated code when PA HP-UX needs TFmode compare or conversion helpers.
- Bridges GCC’s expected helper naming/behavior to HP’s libc quad ABI instead of implementing full software TFmode locally.

## Risks
- Layout assumptions in the unions are ABI-sensitive; changing long-double representation breaks sign manipulation and packed conversions.
- `_U_Qfcmp` masks encode HP-specific compare semantics, so incorrect masks would invert unordered/equality behavior.
- The unsigned conversion helpers depend on HP signed conversion behavior rather than explicit range-checked logic.

## Test/Build Signals
- Important runtime signals are long-double comparison tests, NaN/unordered behavior, and unsigned conversion edge cases.
- The LP64 shim’s comment about the HP return-value quirk is a strong cue that ABI regression tests matter more than generic unit structure here.
