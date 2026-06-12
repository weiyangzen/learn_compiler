# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/zvbb_vandn_vx_constraint.c

## Purpose
Checks `vandn.vx` scalar-operand constraint handling for 64-bit vectors on RV32, including the case where a 32-bit scalar should still remain a scalar operand instead of being expanded to a full vector.

## Important APIs/Data Structures
- Intrinsics/macros: __riscv_vandn_vx_u64m1

## Control Flow
Two wrappers call the same intrinsic. One takes a full-width scalar parameter; the other feeds a 32-bit local into a 64-bit vector/scalar intrinsic so the backend must decide whether scalar extension can stay in `.vx` form.

## Dependencies
- Headers: riscv_vector.h
- DejaGnu mode: compile }
- Primary compile options: -march=rv32gc_zvbb_zve64x -mabi=ilp32 -O3

## Integration Points
- Exercises the `riscv_vector.h` intrinsic API surface, so it touches both front-end builtin registration and backend expanders/patterns.
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.

## Risks
- Operand-constraint regressions may convert a scalar operand into an unnecessary vector move, or pick a `.vv` form when a `.vx`/`.vf` form should have been used.

## Test/Build Signals
Compile mode: compile }. Target/options: -march=rv32gc_zvbb_zve64x -mabi=ilp32 -O3. Assembler/body signals: scan-assembler-times {vandn\.vv\s+v[0-9]+,\s*v[0-9]+,\s*v[0-9]; scan-assembler-times {vandn\.vx\s+v[0-9]+,\s*v[0-9]+,\s*a[0-9].
