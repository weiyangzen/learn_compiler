# Research: sources/gcc/libgcc/config/pru/eqf.c

## Purpose
This file is the single-precision counterpart to `eqd.c`, implementing PRU ABI software-float equality for `float`.

## Important APIs/Data Structures
- `CMPtype __pruabi_eqf(SFtype a, SFtype b)`.
- Soft-fp single-precision macros: `FP_DECL_S`, `FP_UNPACK_RAW_S`, `FP_CMP_EQ_S`, `FP_HANDLE_EXCEPTIONS`.

## Control Flow
- Unpacks raw single-precision operands, compares them for equality through soft-fp, handles exceptions, and returns `!r` in libgcc compare-helper form.

## Dependencies
- Includes `<soft-fp/soft-fp.h>` and `<soft-fp/single.h>`.
- Depends on PRU soft-fp machine configuration.

## Integration Points
- Called for PRU software-float `float == float` operations lowered to libgcc helpers.

## Risks
- Same ABI-return inversion and NaN-handling sensitivity as `eqd.c`.

## Test/Build Signals
- Same validation shape as `eqd.c`, but for single-precision edge cases and signaling NaNs.
