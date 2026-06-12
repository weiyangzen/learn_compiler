# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/xtheadvector/vzext.c

## Purpose
This regression test checks that GCC does not emit `th.vzext.vf2` for the given widening/sign-extension pattern under `xtheadvector`. The source constructs a sequence of RVV strided load, widen-add, and widen-macc operations that previously risked being lowered through the forbidden instruction form.

## Important APIs/Data Structures
Important APIs are RVV intrinsics such as __riscv_vlse8_v_u8m1, __riscv_vwaddu_vx_u16m2, __riscv_vwmaccu_vx_u32m4. The file also defines a flexible-array-containing struct type and uses global objects `c`, `d`, `e`, and `f` to create the memory and scalar inputs that feed the vector pipeline.

## Control Flow
The function `g` is straight-line but nontrivial: perform a strided 8-bit load, widen it through `vwadd`/`vwaddu`, then consume the widened vector in `vwmacc`/`vwmaccu` before passing the accumulator to `c(...)`. The sequence is chosen to expose a backend instruction-selection corner case rather than to compute a meaningful algorithm.

## Dependencies
The test depends on `riscv_vector.h`, RV64 xtheadvector code generation, and backend legality checks for extension-related opcodes. It also depends on the compiler correctly handling flexible-array member references used to derive the stride input.

## Integration Points
This file integrates ordinary RVV intrinsic lowering with T-Head-specific backend selection restrictions. It is specifically guarding against an unwanted target-specific extension instruction appearing in a more complex widening pipeline.

## Risks
Negative assembly scans are narrow: they prove the forbidden opcode was not emitted, but not that the replacement sequence is optimal or even fully correct. The unusual global setup may also make the reproducer sensitive to optimizer changes.

## Test/Build Signals
The compile-only signal is `scan-assembler-not {th\.vzext\.vf2}` under `-march=rv64gc_xtheadvector -O3`. Passing means the forbidden T-Head extension instruction does not appear in the final assembly.

