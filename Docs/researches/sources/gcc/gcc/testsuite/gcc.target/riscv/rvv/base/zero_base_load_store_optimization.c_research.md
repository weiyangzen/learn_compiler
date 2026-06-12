# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/zero_base_load_store_optimization.c

## Purpose
Checks that RVV memory intrinsics using a null base pointer fold directly to `zero`-based addressing modes without synthesizing a temporary register loaded with literal zero.

## Important APIs/Data Structures
- Intrinsics/macros: __riscv_vle32_v_i32m1, __riscv_vle32_v_u32m1, __riscv_vle32_v_f32m1, __riscv_vse32_v_i32m1, __riscv_vse32_v_u32m1, __riscv_vse32_v_f32m1, __riscv_vlse32_v_i32m1, __riscv_vlse32_v_u32m1, __riscv_vlse32_v_f32m1, __riscv_vsse32_v_i32m1, __riscv_vsse32_v_u32m1, __riscv_vsse32_v_f32m1, and 12 more.

## Control Flow
The file is organized in four straight-line sections: unit-stride load/store, strided load/store, unordered indexed load/store, and ordered indexed load/store. Each wrapper hardcodes the base pointer to null so the emitted address operand can be inspected.

## Dependencies
- Headers: riscv_vector.h
- DejaGnu mode: compile }
- Primary compile options: -march=rv64gcv -mabi=lp64 -O3

## Integration Points
- Exercises the `riscv_vector.h` intrinsic API surface, so it touches both front-end builtin registration and backend expanders/patterns.
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.

## Risks
- Backend address canonicalization could regress and materialize a literal zero in a general-purpose register, which would be semantically harmless but indicates a missed optimization.

## Test/Build Signals
Compile mode: compile }. Target/options: -march=rv64gcv -mabi=lp64 -O3. Assembler/body signals: scan-assembler-times {v[ls]e[0-9]+\.v\s+v[0-9]+,\s*0\(zero\); scan-assembler-times {v[ls]se[0-9]+\.v\s+v[0-9]+,\s*0\(zero\),\s*[ax][0-9]+; scan-assembler-times {v[ls][uo]xei[0-9]+\.v\s+v[0-9]+,\s*\(zero\),\s*v[0-9]+; scan-assembler-not {li\s+[a-x][0-9]+,\s*0.
