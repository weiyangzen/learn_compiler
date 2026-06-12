# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/zvbb-intrinsic.c

## Purpose
Broad intrinsic coverage for the `zvbb` extension, verifying wrapper prototypes, masked/tail-undisturbed variants, and expected mnemonic selection for bit-manipulation vector operations.

## Important APIs/Data Structures
- Intrinsics/macros: __riscv_vandn_vv_u8mf8, __riscv_vandn_vx_u32m1, __riscv_vandn_vv_u32m2_m, __riscv_vandn_vx_u16mf2_m, __riscv_vandn_vv_u32m4_tumu, __riscv_vandn_vx_u64m4_tumu, __riscv_vbrev_v_u8m8, __riscv_vbrev_v_u16m1_m, __riscv_vbrev_v_u32m4_tumu, __riscv_vbrev8_v_u16mf4, __riscv_vbrev8_v_u32m1_m, __riscv_vbrev8_v_u64m1_tumu, and 25 more.

## Control Flow
The file is a flat set of wrappers around 37 `zvbb` intrinsics. There is no branching; variation comes from unmasked, masked, and `_tumu` signatures plus scalar-vs-vector second operands.

## Dependencies
- Headers: riscv_vector.h
- DejaGnu mode: compile }
- Primary compile options: -march=rv64gc_zvbb_zve64x -mabi=lp64d

## Integration Points
- Exercises the `riscv_vector.h` intrinsic API surface, so it touches both front-end builtin registration and backend expanders/patterns.
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.
- Observes the RVV configuration path (`vsetvli`/`vsetivli` or `vsetvl` builtins), which is where extension restrictions and AVL choices surface.

## Risks
- The test is code-shape oriented, so backend pattern renaming, instruction selection drift, or front-end builtin rule changes are the main failure modes.

## Test/Build Signals
Compile mode: compile }. Target/options: -march=rv64gc_zvbb_zve64x -mabi=lp64d. Assembler/body signals: scan-assembler-times {vsetvli\s*zero,\s*[a-x0-9]+,\s*[a-x0-9]+,m[a-x0-9]+,\s*ta,\s*ma; scan-assembler-times {vsetvli\s*zero,\s*[a-x0-9]+,\s*[a-x0-9]+,m[a-x0-9]+,\s*tu,\s*mu; scan-assembler-times {vandn\.vv\s+v[0-9]+,\s*v[0-9]+,\s*v[0-9]; scan-assembler-times {vandn\.vv\s+v[0-9]+,\s*v[0-9]+,\s*v[0-9]+,\s*v0.t; scan-assembler-times {vandn\.vx\s+v[0-9]+,\s*v[0-9]+,\s*a[0-9]; plus 23 more `dg-final` checks.
