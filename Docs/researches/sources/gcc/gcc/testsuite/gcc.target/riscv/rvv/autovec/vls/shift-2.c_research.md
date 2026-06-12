# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/shift-2.c

## Purpose
This file is the unsigned vector-vector right shift regression. It covers 46 fixed-length `uint8_t`/`uint16_t`/`uint32_t`/`uint64_t` cases and checks how many of them lower to `vsrl.vv` under RVV.

## Important APIs/Data Structures
- `DEF_OP_VV(shift, n, type, >>)` is reused here with unsigned element types.
- Width coverage matches `shift-1.c`: 13 8-bit cases, 12 16-bit cases, 11 32-bit cases, and 10 64-bit cases.
- The file-level postcondition requires exactly 19 `vsrl.vv` instructions and no `csrr`.

## Control Flow
No handwritten procedural logic is present. Macro expansion likely generates straight-line per-lane logical right shifts, and the test harness validates only the emitted assembler form.

## Dependencies
The test depends on `def.h`, RVV ISA support, and the scheduler-suppression flags used across the shift family. Those options help preserve a stable instruction pattern for scanning.

## Integration Points
The backend integration point is unsigned vector shift lowering in GCC's RISC-V port. The low `vsrl.vv` count relative to the number of instantiations indicates the file is tracking selective use of that instruction rather than a one-to-one mapping.

## Risks
This is a brittle code-shape test with hidden complexity in the uninspected macro body. Since only 19 `vsrl.vv` instructions are expected from 46 generated cases, a reader cannot infer the complete lowering strategy from this file alone.

## Test/Build Signals
The required signals are exactly 19 `vsrl.vv` instructions and no `csrr`. That defines the accepted backend behavior for the covered unsigned shift cases.
