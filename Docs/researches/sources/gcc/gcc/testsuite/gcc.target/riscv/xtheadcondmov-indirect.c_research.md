# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/xtheadcondmov-indirect.c

## Purpose
Covers conditional-move lowering for the `xtheadcondmov` extension. The wrappers encode equality, nonzero, register, and immediate variants so instruction selection can be pinned to the expected `th.mveqz` or `th.mvnez` forms.

## Important APIs/Data Structures
- Test entry points: `ConEmv_imm_imm_reg, ConEmv_imm_reg_reg, ConEmv_reg_imm_reg, ConEmv_reg_reg_reg, ConNmv_imm_imm_reg, ConNmv_imm_reg_reg, ConNmv_reg_imm_reg, ConNmv_reg_reg_reg`.
- Data shape is intentionally simple so code-generation differences are attributable to target options rather than library behavior.

## Control Flow
The file uses a bank of compact wrappers to isolate many related lowering cases. The visible code contains 0 loop construct(s), 8 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most functions are single-purpose probes with almost no ambient control flow.

## Dependencies
- Compiler options under test: `-march=rv32gc_xtheadcondmov, -march=rv64gc_xtheadcondmov`.
- Harness mode and gating: `/* { dg-do compile { target { ! riscv_abi_e } } } */, /* { dg-skip-if "" { *-*-* } {"-O0" "-Os" "-Og" "-Oz" "-flto" } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times "addi\t" 5 } } */, /* { dg-final { scan-assembler-times "li\t" 4 } } */, /* { dg-final { scan-assembler-times "sub\t" 4 } } */, /* { dg-final { scan-assembler-times "th.mveqz\t" 4 } } */, and 1 more`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile { target { ! riscv_abi_e } } } */`
- `/* { dg-options "-march=rv32gc_xtheadcondmov" { target { rv32 } } } */`
- `/* { dg-options "-march=rv64gc_xtheadcondmov" { target { rv64 } } } */`
- `/* { dg-skip-if "" { *-*-* } {"-O0" "-Os" "-Og" "-Oz" "-flto" } } */`
- `/* { dg-final { scan-assembler-times "addi\t" 5 } } */`
- `/* { dg-final { scan-assembler-times "li\t" 4 } } */`
- `/* { dg-final { scan-assembler-times "sub\t" 4 } } */`
- `/* { dg-final { scan-assembler-times "th.mveqz\t" 4 } } */`
- `/* { dg-final { scan-assembler-times "th.mvnez\t" 4 } } */`
