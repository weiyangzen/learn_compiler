# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/maxv_u64.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for 64-bit unsigned integer max reduction to a scalar integer result. It validates that the ACLE call lowers to `umaxv` followed by the correct scalar extraction sequence for the target width.

## Important APIs/Data Structures
Primary APIs are `svmaxv_u64` and overloaded `svmaxv` with `TEST_REDUCTION_X` as the harness macro. The vector operand uses `svuint64_t`, the scalar result type is `uint64_t`, and the result transfer is width-sensitive: the integer return register path via `x0` plus `fmov`.

## Control Flow
Each file contains a single straight-line reduction function. The macro expansion feeds predicate `p0` and vector `z0` into the intrinsic, then the expected assembly pattern checks both the reduction opcode and the final scalar extraction into the C return register.

## Dependencies
The only explicit source dependency is `#include "test_sve_acle.h"`, which supplies the ACLE declarations, the `TEST_*` macro harnesses, and the supporting typedefs used by the test cases. The file also depends on DejaGnu/GCC testsuite plumbing through the leading `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }` directive, which turns the adjacent comment regexes into assembly assertions after compilation.

## Integration Points
This test covers the integration between ACLE reduction intrinsics, backend scalarization of SVE predicate-selected results, and ABI-visible return register handling. For narrower lanes the matcher expects an `umov` from a SIMD subregister, while 64-bit cases use `fmov` from a D register into `x0`.

## Risks
The main regression surface is scalar extraction after the vector reduction. GCC can choose the correct `umaxv` but still break the tests by using the wrong move width, the wrong GPR, or an unexpected extra copy on the return path.

## Test/Build Signals
The pass/fail signal is the `check-function-bodies` matcher. This file contains 1 named reduction case(s) and expects instructions such as `fmov, ret, umaxv`.
