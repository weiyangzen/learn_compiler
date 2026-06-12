# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/synthesis-7.c

## Purpose
Exercises RISC-V constant materialization over a very large bank of tiny return wrappers. Instead of asserting one exact sequence per constant, the test fixes the aggregate instruction mix so backend changes in immediate synthesis show up as count deltas worth reviewing.

## Important APIs/Data Structures
- Test entry points: `foo_0xfffff7fe7ffff7ff, foo_0xffffeffe7ffff7ff, foo_0xffffdffe7ffff7ff, foo_0xffffbffe7ffff7ff, foo_0xffff7ffe7ffff7ff, foo_0xfffefffe7ffff7ff, foo_0xfffdfffe7ffff7ff, foo_0xffffeffd7ffff7ff, foo_0xffffbffd7ffff7ff, foo_0xfffefffd7ffff7ff, and 1505 more`.
- Data shape is intentionally simple so code-generation differences are attributable to target options rather than library behavior.

## Control Flow
The file uses a bank of compact wrappers to isolate many related lowering cases. The visible code contains 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most functions are single-purpose probes with almost no ambient control flow.

## Dependencies
- Compiler options under test: `-march=rv64gcb`.
- Harness mode and gating: `/* { dg-do compile { target { ! riscv_abi_e } } } */, /* { dg-require-effective-target rv64 } */, /* { dg-skip-if "" { *-*-* } { "-O0" "-Og" "-O2" "-O3" "-Os" "-Oz" "-flto" } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times "\\t(add|addi|bseti|li|ret|sh1add|sh2add|sh3add|slli|bclri)" 7575 } } */`.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile { target { ! riscv_abi_e } } } */`
- `/* { dg-require-effective-target rv64 } */`
- `/* { dg-skip-if "" { *-*-* } { "-O0" "-Og" "-O2" "-O3" "-Os" "-Oz" "-flto" } } */`
- `/* { dg-options "-march=rv64gcb" } */`
- `/* { dg-final { scan-assembler-times "\\t(add|addi|bseti|li|ret|sh1add|sh2add|sh3add|slli|bclri)" 7575 } } */`
