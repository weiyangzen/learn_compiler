# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/synthesis-9.c

## Purpose
Exercises RISC-V constant materialization over a very large bank of tiny return wrappers. Instead of asserting one exact sequence per constant, the test fixes the aggregate instruction mix so backend changes in immediate synthesis show up as count deltas worth reviewing.

## Important APIs/Data Structures
- Test entry points: `foo_0xf857f2def857f2de, foo_0x99660e6399660e63, foo_0x937f1b75937f1b75, foo_0xb5019fa0b5019fa0, foo_0xb828e6c1b828e6c1, foo_0x839d87e9839d87e9, foo_0xc29617c1c29617c1, foo_0xa4118119a4118119, foo_0x8c01df7d8c01df7d, foo_0xf0e23d6bf0e23d6b`.
- Data shape is intentionally simple so code-generation differences are attributable to target options rather than library behavior.

## Control Flow
The file uses a bank of compact wrappers to isolate many related lowering cases. The visible code contains 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most functions are single-purpose probes with almost no ambient control flow.

## Dependencies
- Compiler options under test: `-march=rv64gc_zba_zbb_zbkb_zbs`.
- Harness mode and gating: `/* { dg-do compile { target { ! riscv_abi_e } } } */, /* { dg-require-effective-target rv64 } */, /* { dg-skip-if "" { *-*-* } { "-O0" "-Og" "-O2" "-O3" "-Os" "-Oz" "-flto" } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times "\\t(add|addi|bseti|li|pack|ret|sh1add|sh2add|sh3add|slli|srli|xori)" 40 } } */`.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile { target { ! riscv_abi_e } } } */`
- `/* { dg-require-effective-target rv64 } */`
- `/* { dg-skip-if "" { *-*-* } { "-O0" "-Og" "-O2" "-O3" "-Os" "-Oz" "-flto" } } */`
- `/* { dg-options "-march=rv64gc_zba_zbb_zbkb_zbs" } */`
- `/* { dg-final { scan-assembler-times "\\t(add|addi|bseti|li|pack|ret|sh1add|sh2add|sh3add|slli|srli|xori)" 40 } } */`
