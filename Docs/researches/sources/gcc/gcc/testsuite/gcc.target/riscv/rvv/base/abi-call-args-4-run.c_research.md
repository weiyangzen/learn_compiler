# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/abi-call-args-4-run.c

## Purpose
This runtime test validates that the large-return and tuple-return calling-convention cases in `abi-call-args-4.c` produce the same semantic result regardless of argument ordering.

## Important APIs/Data Structures
The driver uses VL queries, scalar buffer setup, reduction intrinsics such as `__riscv_vredsum_vs_i64m8_i64m1`, scalar extraction with `__riscv_vmv_x_s_i64m1_i64`, and direct tuple stores by writing the returned `vint8m1x8_t` into a byte array.

## Control Flow
The program synthesizes scalar input buffers, computes a scalar golden result for the widening pipeline, calls `foo1` through `foo4`, reduces each returned `vint64m8_t`, and compares against the golden sum. It then calls `foo5`, stores the returned tuple, and byte-compares it against the expected buffer.

## Dependencies
The file depends on `abi-call-args-4.c`, `riscv_vector.h`, `<stdint-gcc.h>` for fixed-width integer declarations, and standard C support for initialization and failure.

## Integration Points
This binds arithmetic correctness to the ABI contract: the backend must not only compute the right value but also return it in the register grouping that the caller-side RVV type interpretation expects.

## Risks
The major risks are silent corruption of wide return groups, tuple lane permutation bugs, and mismatches that only appear when the same logical computation is invoked with different RVV argument orders.

## Test/Build Signals
options: "-O1"  extra directives: abi-call-args-4.c 
