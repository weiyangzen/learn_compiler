# Research: sources/gcc/libgcc/config/riscv/multi3.c

## Purpose
This file implements double-word integer multiplication for RISC-V in portable C, especially relevant on RV32 where a full 128-bit product helper is needed.

## Important APIs/Data Structures
- `DWtype __multi3(DWtype u, DWtype v)`.
- Uses `DWunion`, `UWtype`, and `__muluw3` from `libgcc2.h`.
- `LIBGCC2_UNITS_PER_WORD` is set from `__riscv_xlen / 8`.

## Control Flow
- On RV32, `__multi3` is the distinct double-word helper; on RV64 it aliases `__muldi3`.
- Splits each operand into low/high halves using `DWunion`.
- Multiplies the low halves with a bit-serial loop that tracks low-half accumulation, high-half carry, and the shifted multiplicand high spill.
- Stores the low-half product, then adds the cross products `vv.low * uu.high` and `uu.low * vv.high` into the high half with `__muluw3`.

## Dependencies
- Depends on `tconfig.h`, `tsystem.h`, `coretypes.h`, `tm.h`, `libgcc_tm.h`, and `libgcc2.h`.
- Uses libgcc internal scalar unions and helper functions.

## Integration Points
- Used when the compiler needs a multiword multiply helper beyond the native XLEN.
- Complements `muldi3.S` for narrower/higher-width runtime multiplication needs.

## Risks
- Multiword carry handling is delicate; bugs would usually only show up on cross-term-heavy operands.
- The algorithm assumes the low-half multiply loop matches `__umulsidi3` behavior described in comments.

## Test/Build Signals
- Validation should emphasize operands with nonzero high halves, carry-heavy cross products, and RV32/RV64 aliasing behavior.
