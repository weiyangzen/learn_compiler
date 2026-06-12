# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/vxrm-8.c

## Purpose
Checks VXRM CSR management around fixed-point RVV intrinsics, covering hoisting, reuse across loops, separation of different rounding modes, and forced re-materialization when a call or inline asm may clobber the state.

## Important APIs/Data Structures
- Intrinsics/macros: __riscv_vle32_v_i32m1, __riscv_vle32_v_i32m1_tu, __riscv_vaadd_vx_i32m1, __RISCV_VXRM_RDN, __riscv_vse32_v_i32m1
- VXRM constants: `__RISCV_VXRM_RNU`, `__RISCV_VXRM_RNE`, `__RISCV_VXRM_RDN`, `__RISCV_VXRM_ROD` or intrinsic arguments that expect the same 0..3 range.

## Control Flow
The file loads a vector, performs fixed-point intrinsics with explicit rounding-mode arguments, and stores the result. A loop repeats the pattern so CSR hoisting (or prevention of hoisting) is visible in the final assembly.

## Dependencies
- Headers: riscv_vector.h
- DejaGnu mode: compile }
- Primary compile options: -march=rv64gcv -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2

## Integration Points
- Exercises the `riscv_vector.h` intrinsic API surface, so it touches both front-end builtin registration and backend expanders/patterns.
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.
- Observes the RVV configuration path (`vsetvli`/`vsetivli` or `vsetvl` builtins), which is where extension restrictions and AVL choices surface.
- Touches CSR state tracking for `vxrm`, which requires cooperation between intrinsic lowering, side-effect modeling, scheduling, and calls/asm clobbers.

## Risks
- CSR state tracking bugs can be subtle: over-hoisting changes semantics, while under-hoisting bloats code and may hide scheduler or call-clobber issues.

## Test/Build Signals
Compile mode: compile }. Target/options: -march=rv64gcv -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2. Assembler/body signals: scan-assembler-times {vsetivli\s+zero,\s*4,\s*e32,\s*m1,\s*tu,\s*m[au]; scan-assembler-times {csrwi\s+vxrm,\s*2; scan-assembler-times {\.L[0-9]+:\s+vle32\.v.
