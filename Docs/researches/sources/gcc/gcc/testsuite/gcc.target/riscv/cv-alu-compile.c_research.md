# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/cv-alu-compile.c

## Purpose
Checks lowering or availability of CORE-V extension builtins, ranging from ALU and MAC operations to SIMD operations and branch-immediate forms.

## Important APIs/Data Structures
- Test entry points: `foo0`, `foo1`, `foo2`, `foo3`, `foo4`, `foo5`, `foo6`, `foo7`, and 22 more. These are the observable units the DejaGnu harness compiles or executes.
- Key builtins/intrinsics: `__builtin_riscv_cv_alu_addN`, `__builtin_riscv_cv_alu_addRN`, `__builtin_riscv_cv_alu_adduN`, `__builtin_riscv_cv_alu_adduRN`, `__builtin_riscv_cv_alu_clip`, `__builtin_riscv_cv_alu_clipu`, `__builtin_riscv_cv_alu_extbs`, `__builtin_riscv_cv_alu_extbz`, `__builtin_riscv_cv_alu_exths`, `__builtin_riscv_cv_alu_exthz`, and 10 more. They are the primary backend hooks under test.
- External state: `d`, `e`, `f`. The file uses these declarations to keep code generation visible without needing full definitions in the test source.
- Notable types/data shapes: `int`, `void`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.
- Headers consumed: `stdint.h`. These headers expose target-specific intrinsic declarations or standard types used by the test.

## Control Flow
The file uses a bank of compact wrappers (`foo0`, `foo1`, `foo2`, `foo3`, `foo4`, `foo5`, plus 24 additional helper/wrapper function(s)) to trigger distinct lowering paths while keeping the surrounding control flow minimal. Across the file there are 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s); most functions are single-purpose probes rather than reusable runtime logic.

## Dependencies
- Header dependencies: `stdint.h`.
- Effective-target gating: `{ dg-require-effective-target cv_alu }`.
- Compiler options under test: `{ dg-options "-march=rv32i_xcvalu -mabi=ilp32" }`.
- Backend entry points: `__builtin_riscv_cv_alu_addN`, `__builtin_riscv_cv_alu_addRN`, `__builtin_riscv_cv_alu_adduN`, `__builtin_riscv_cv_alu_adduRN`, `__builtin_riscv_cv_alu_clip`, `__builtin_riscv_cv_alu_clipu`, `__builtin_riscv_cv_alu_extbs`, `__builtin_riscv_cv_alu_extbz`, `__builtin_riscv_cv_alu_exths`, `__builtin_riscv_cv_alu_exthz`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. At the compiler boundary it exercises target hooks through `__builtin_riscv_cv_alu_addN`, `__builtin_riscv_cv_alu_addRN`, `__builtin_riscv_cv_alu_adduN`, `__builtin_riscv_cv_alu_adduRN`, `__builtin_riscv_cv_alu_clip`, `__builtin_riscv_cv_alu_clipu`, and related builtins. Success is consumed by follow-on harness checks including `{ dg-final { scan-assembler-times "cv\.addn\t\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),0" 1 { target { no-opts "-O1" no-opts "-O2" no-opts "-O3" no-opts "-Og" no-opts "-Oz" no-opts "-Os" } } } }`, `{ dg-final { scan-assembler-times "cv\.addn\t\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),7" 1 } }`, `{ dg-final { scan-assembler-times "cv\.addn\t\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),31" 1 } }`, `{ dg-final { scan-assembler-times "cv\\.addnr\t" 1 } }`, and additional final scans.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- Optimization level matters here; the file already encodes exclusions for modes where the optimizer would not form the expected pattern, so pass-pipeline changes are a concrete regression risk.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.
- Vendor-extension tests are exposed to churn in builtin spelling or availability rules, which can cause front-end and backend failures that look similar but originate in different compiler layers.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-march=rv32i_xcvalu -mabi=ilp32" }`.
- Required targets/features: `{ dg-require-effective-target cv_alu }`.
- Final verification: `{ dg-final { scan-assembler-times "cv\.addn\t\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),0" 1 { target { no-opts "-O1" no-opts "-O2" no-opts "-O3" no-opts "-Og" no-opts "-Oz" no-opts "-Os" } } } }`; `{ dg-final { scan-assembler-times "cv\.addn\t\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),7" 1 } }`; `{ dg-final { scan-assembler-times "cv\.addn\t\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),31" 1 } }`; `{ dg-final { scan-assembler-times "cv\\.addnr\t" 1 } }`; `{ dg-final { scan-assembler-times "cv\.addrn\t\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),0" 1 } }`; `{ dg-final { scan-assembler-times "cv\.addrn\t\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),7" 1 } }`; `{ dg-final { scan-assembler-times "cv\.addrn\t\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),31" 1 } }`; `{ dg-final { scan-assembler-times "cv\\.addrnr\t" 1 } }`; `{ dg-final { scan-assembler-times "cv\.addun\t\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),0" 1 { target { no-opts "-O1" no-opts "-O2" no-opts "-O3" no-opts "-Og" no-opts "-Oz" no-opts "-Os" } } } }`; `{ dg-final { scan-assembler-times "cv\.addun\t\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),\(\?\:t\[0-6\]\|a\[0-7\]\|s\[1-11\]\),7" 1 } }`; additional final checks omitted for brevity.
