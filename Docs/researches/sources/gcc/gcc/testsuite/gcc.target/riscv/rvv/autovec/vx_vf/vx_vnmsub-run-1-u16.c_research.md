# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vx_vnmsub-run-1-u16.c
## Purpose
This file is a runtime RVV autovectorization test for the ternary `nmsub` pattern specialized to `uint16_t` lanes. It configures a generated test body plus a shared runner rather than spelling out the arithmetic in ordinary C.

## Important APIs/Data Structures
The core bindings are `T=uint16_t`, `NAME=nmsub`, and `TEST_DATA=TEST_TERNARY_DATA_WRAP(T, NAME)`. `DEF_VX_TERNARY_CASE_1_WRAP(T, *, -, NAME)` instantiates the ternary update kernel from the shared template. `#define TEST_RUN(T, NAME, vd, vs2, rs1, n) \` provides the callback shape expected by the shared runtime harness. The data contract is lane-wise update of `vd` from `vs2` and scalar `rs1`, with exact semantics supplied by the selected wrapper case.

## Control Flow
Compilation expands the `DEF_VX_TERNARY_*` macro into the test kernel for this specific operation and type. The included `vx_ternary_run.h` then walks the predefined cases, passes destination and operand buffers into `TEST_RUN`, and validates the mutated destination buffer against expectations. A mismatch causes the harness to abort, which makes the executable fail the DejaGNU run step.

## Dependencies
The DejaGNU driver line is `/* { dg-do run { target { riscv_v } } } */`. Key test options or gating are carried by `/* { dg-additional-options "-std=c99 --param=gpr2vr-cost=0" } */`. Source-level dependencies are the included headers `"vx_ternary.h"`, `"vx_ternary_data.h"`, `"vx_ternary_run.h"`. The detailed ternary kernel template, test vectors, and runner live in `vx_ternary.h`, `vx_ternary_data.h`, and `vx_ternary_run.h`, which are referenced here but not part of the allowed source set.

## Integration Points
This file plugs into the `vx_vf` ternary test family that exercises vector-scalar fused or compound operations through a consistent macro harness. Its integration value is verifying that GCC preserves the specific ternary semantics encoded by the chosen wrapper case when autovectorizing RVV code.

## Risks
The semantics are one level removed in shared headers, so misuse of case numbers or operator arguments would change the tested instruction family without changing the overall file shape. Because the harness validates only prepared vectors, edge cases not encoded in the shared dataset are outside the coverage of this individual source. As with the binary `vx_vf` tests, the forced low vector cost can hide heuristic regressions that appear only under default cost settings.

## Test/Build Signals
`/* { dg-do run { target { riscv_v } } } */` marks this as a runtime test. `/* { dg-additional-options "-std=c99 --param=gpr2vr-cost=0" } */` steers compilation toward the intended vector path. Passing requires clean compilation plus exact match between computed and expected destination lanes in the shared runner.
