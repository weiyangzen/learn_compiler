# Research: sources/gcc/libgcc/config/pru/eqd.c

## Purpose
This file implements the PRU ABI double-precision equality helper using GCC’s soft-fp framework.

## Important APIs/Data Structures
- `CMPtype __pruabi_eqd(DFtype a, DFtype b)`.
- Soft-fp macros: `FP_DECL_EX`, `FP_DECL_D`, `FP_UNPACK_RAW_D`, `FP_CMP_EQ_D`, `FP_HANDLE_EXCEPTIONS`.

## Control Flow
- Declares soft-fp exception state and unpacked operands.
- Unpacks raw `DFtype` inputs into soft-fp internal form.
- Performs equality comparison with signaling-NaN handling enabled by the final `1` argument.
- Flushes pending exceptions and returns `!r`, matching the libgcc compare-result convention used here.

## Dependencies
- Includes `<soft-fp/soft-fp.h>` and `<soft-fp/double.h>`.
- Behavior is parameterized by PRU `sfp-machine.h`.

## Integration Points
- Used by PRU-generated code for `double == double` when software floating point is in use.

## Risks
- The return convention is inverted relative to a normal C boolean and must match GCC’s compare-helper ABI expectations.
- NaN/exception behavior comes entirely from the soft-fp macros, so target configuration drift would alter semantics.

## Test/Build Signals
- Important cases are equal numbers, unequal numbers, signed zeros, NaNs, and signaling-NaN exception propagation.
