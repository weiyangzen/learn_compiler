# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/vssubu-2.c

## Purpose
Checks that saturating unsigned subtract with a zero scalar and zero AVL is optimized away instead of emitting a useless `vssubu` instruction.

## Important APIs/Data Structures
- Intrinsics/macros: __riscv_vssubu_vx_u64m1

## Control Flow
The file is one wrapper that returns the result of a saturating subtract intrinsic called with scalar zero and AVL zero. There is no runtime branching; the regression signal is the absence of the target instruction.

## Dependencies
- Headers: riscv_vector.h
- DejaGnu mode: compile }
- Primary compile options: -O2 -march=rv32gcv -mabi=ilp32d

## Integration Points
- Exercises the `riscv_vector.h` intrinsic API surface, so it touches both front-end builtin registration and backend expanders/patterns.
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.

## Risks
- The optimization being checked is identity-style and may disappear if combine/canonicalization order changes, leaving dead vector instructions in the output.

## Test/Build Signals
Compile mode: compile }. Target/options: -O2 -march=rv32gcv -mabi=ilp32d. Assembler/body signals: scan-assembler-not {\tvssubu.
