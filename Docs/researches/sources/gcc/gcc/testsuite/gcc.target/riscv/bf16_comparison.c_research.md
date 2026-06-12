# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/bf16_comparison.c

## Purpose
Checks BF16 lowering on RISC-V, especially whether comparisons and conversions are routed through the intended helper libcalls and intermediate scalar formats.

## Important APIs/Data Structures
- Test entry points: `bf_lt_bf`, `bf_le_bf`, `bf_gt_bf`, `bf_ge_bf`, `bf_eq_bf`, `bf_lt_const`, `bf_le_const`, `const_gt_bf`, and 2 more. These are the observable units the DejaGnu harness compiles or executes.
- External state: `bf`, `bf1`, `bf2`. The file uses these declarations to keep code generation visible without needing full definitions in the test source.
- Notable types/data shapes: `__bf16`, `void`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file uses a bank of compact wrappers (`bf_lt_bf`, `bf_le_bf`, `bf_gt_bf`, `bf_ge_bf`, `bf_eq_bf`, `bf_lt_const`, plus 4 additional helper/wrapper function(s)) to trigger distinct lowering paths while keeping the surrounding control flow minimal. Across the file there are 0 loop construct(s), 0 conditional(s), and 10 ternary expression(s); most functions are single-purpose probes rather than reusable runtime logic.

## Dependencies
- Compiler options under test: `{ dg-options "-march=rv32i -mabi=ilp32 -O" { target { rv32 } } }`; `{ dg-options "-march=rv64i -mabi=lp64 -O" { target { rv64 } } }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Success is consumed by follow-on harness checks including `{ dg-final { scan-assembler-times "call\t__extendbfsf2" 15 } }`, `{ dg-final { scan-assembler-not "call\t__ltbf2" } }`, `{ dg-final { scan-assembler-not "call\t__lebf2" } }`, `{ dg-final { scan-assembler-not "call\t__gtbf2" } }`, and additional final scans.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-march=rv32i -mabi=ilp32 -O" { target { rv32 } } }`; `{ dg-options "-march=rv64i -mabi=lp64 -O" { target { rv64 } } }`.
- Final verification: `{ dg-final { scan-assembler-times "call\t__extendbfsf2" 15 } }`; `{ dg-final { scan-assembler-not "call\t__ltbf2" } }`; `{ dg-final { scan-assembler-not "call\t__lebf2" } }`; `{ dg-final { scan-assembler-not "call\t__gtbf2" } }`; `{ dg-final { scan-assembler-not "call\t__gebf2" } }`; `{ dg-final { scan-assembler-not "call\t__eqbf2" } }`.
