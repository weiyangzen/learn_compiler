# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/struct/mask_struct_load_noseg-5.c

## Purpose
This compile-only wrapper reruns the masked segmented-load source for the 6-field case with segmented autovectorization disabled. It exists to prove that GCC does not emit RVV segment-load opcodes when `-mno-autovec-segment` is set.

## Important APIs/Data Structures
The file adds no new functions; it includes the matching segmented compile source and inherits its `TEST_LOOP`, `TEST1`, `TEST2`, and `TEST` macro expansion. Its local substance is the compile option change plus the negative assembler assertion.

## Control Flow
All executable control flow lives in the included source. This wrapper only changes the code-generation policy and therefore the expected final assembly pattern.

## Dependencies
It depends directly on the matching compile file `mask_struct_load-5.c`. The wrapper also depends on the RVV backend honoring `-mno-autovec-segment` consistently across all expanded type combinations.

## Integration Points
This file is the compile-time no-segment partner of both the segmented compile test and the no-segment runtime wrapper. Together they validate fallback lowering without changing semantics.

## Risks
Negative opcode assertions are sensitive to backend refactoring: an alternative segmented mnemonic or a new lowering path could require test updates even when correctness is preserved.

## Test/Build Signals
The key signal is the negative assembler check set captured in `dg-do compile`, `-std=c99 -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model -mno-autovec-segment`, `assembler-not v[ls]seg[2-8]e[123468]+.v`.
