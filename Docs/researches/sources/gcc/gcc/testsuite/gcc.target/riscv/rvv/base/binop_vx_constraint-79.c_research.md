# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/binop_vx_constraint-79.c

## Purpose
This file is a GCC RISC-V RVV compile-only testsuite case that verifies signed vector-scalar minimum for the source `sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/binop_vx_constraint-79.c` under `-march=rv32gcv -mabi=ilp32 -O3`. It uses final `scan-assembler*` directives to validate the emitted assembly pattern rather than exact per-function body regexes. It also carries regression coverage for `PR113249`.
The test is specifically interested in RV32 handling of 64-bit scalar/vector interactions, where GCC may legalize a scalar constant through zero-stride vector loads and then rewrite the operation into a vector-vector form.

## Important APIs/Data Structures
- Helper functions under test: `f`.
- RVV vector and mask types used: `vint64m1_t`.
- Primary intrinsics under test: `__riscv_vmin_vx_i64m1`, `__riscv_vmin_vx_i64m1_tu`.
- Policy variants covered: tail-undisturbed `_tu` forms.
- Scalar operands exercised in `_vx` intrinsics: `x`.

## Control Flow
- Each helper follows a load -> operate/compare -> store structure over fixed RVV lengths; this keeps backend pattern selection visible in short assembly sequences.
- Data-producing helpers end with `__riscv_vse*_v_*`, so the test observes the transformed vector value rather than a scalarized result.
- The looped helper repeats the RVV sequence inside a scalar `for` loop, making the test sensitive to scheduler and induction-variable interactions in addition to opcode selection.

## Dependencies
- The file depends on `riscv_vector.h` for intrinsic declarations and RVV vector/mask typedefs.
- DejaGnu drives compilation through `dg-do compile` with `dg-options` set to `-march=rv32gcv -mabi=ilp32 -O3`.
- Extra compiler controls: `-fno-schedule-insns -fno-schedule-insns2`.
- The test depends on GCC testsuite postconditions such as `check-function-bodies` or `scan-assembler*` to decide pass/fail from the emitted assembly alone.

## Integration Points
- This source exercises GCC RVV intrinsic expansion, instruction selection, and final assembly emission for the targeted scalar/vector combination.
- The final scan directives look for: `vlse64.vs+v[0-9]+,s*0([a-x0-9]+),s*zeros+.L[0-9]+:s+`, `vmin.vvs+v[0-9]+,s*v[0-9]+,s*v[0-9]+`, `vmv`.
- The `vmv` expectation is an integration hook into move-elimination behavior, not just into the nominal arithmetic, compare, or slide opcode.
- The `vlse64 ... zero` pattern links this source to the RV32 legalization path that materializes 64-bit scalar constants as vector values before executing a `.vv` operation.

## Risks
- These tests are intentionally brittle: a backend refactor can preserve semantics but still fail the regex by choosing a different valid instruction mix.
- RV32 64-bit cases are especially fragile because constant legalization, broadcast formation, and pointer arithmetic on `void *` can change the assembly shape without changing behavior.
- Cases that disable scheduling are signaling a real stability risk: ordinary instruction motion can break adjacency-sensitive or label-sensitive assembly checks.

## Test/Build Signals
- This is a compile-only signal; there is no runtime harness or semantic assertion beyond successful compilation and matching assembly.
- Function count: `1` helper(s); body style: `scan-assembler`.
- Assembly signals checked in this file: `vlse64.vs+v[0-9]+,s*0([a-x0-9]+),s*zeros+.L[0-9]+:s+`, `vmin.vvs+v[0-9]+,s*v[0-9]+,s*v[0-9]+`, `vmv`.
- The extra no-scheduling flags indicate the expected assembly order matters for the regression being covered.
