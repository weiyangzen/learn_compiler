# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/vcreate.c

## Purpose
Validates `vcreate` tuple/vector composition intrinsics and checks that high optimization avoids redundant whole-register move instructions when assembling larger vector groups or tuple groups.

## Important APIs/Data Structures
- Intrinsics/macros: __riscv_vcreate_v_f16m1_f16m2, __riscv_vcreate_v_f32m1_f32m2, __riscv_vcreate_v_f64m1_f64m4, __riscv_vcreate_v_i8m1_i8m2, __riscv_vcreate_v_i16m1_i16m8, __riscv_vcreate_v_i32m2_i32m4, __riscv_vcreate_v_i64m2_i64m8, __riscv_vcreate_v_u8m1_u8m2, __riscv_vcreate_v_u16m1_u16m8, __riscv_vcreate_v_u32m2_u32m8, __riscv_vcreate_v_u64m2_u64m4, __riscv_vcreate_v_f16mf4x2, and 26 more.
- Tuple/vector typedefs: f16m1_f16m2, f32m1_f32m2, f64m1_f64m4, i8m1_i8m2, i16m1_i16m8, i32m2_i32m4, i64m2_i64m8, u8m1_u8m2, u16m1_u16m8, u32m2_u32m8, and 28 more.

## Control Flow
The file is a large set of straight-line wrappers. Each function accepts the component vectors or tuple fields, forwards them to one `vcreate` intrinsic, and returns the assembled result; the test relies on optimization to remove any redundant moves.

## Dependencies
- Headers: riscv_vector.h
- DejaGnu mode: compile }
- Primary compile options: -march=rv64gcv_zvfh -mabi=lp64 -O3
- Additional test harness options: -fno-schedule-insns -fno-schedule-insns2

## Integration Points
- Exercises the `riscv_vector.h` intrinsic API surface, so it touches both front-end builtin registration and backend expanders/patterns.
- Touches GCC handling of RVV tuple typedefs, tuple register groups, and tuple memory layout decisions.
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.

## Risks
- The test is code-shape oriented, so backend pattern renaming, instruction selection drift, or front-end builtin rule changes are the main failure modes.

## Test/Build Signals
Compile mode: compile }. Target/options: -march=rv64gcv_zvfh -mabi=lp64 -O3. Extra options: -fno-schedule-insns -fno-schedule-insns2. Assembler/body signals: scan-assembler-not {vmv1r.v\s+v[0-9]+,\s*v[0-9]+; scan-assembler-not {vmv2r.v\s+v[0-9]+,\s*v[0-9]+; scan-assembler-not {vmv4r.v\s+v[0-9]+,\s*v[0-9]+.
