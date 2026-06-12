# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/clamp_2.c

## Purpose
optimizer/code-generation test that checks clamp idiom lowering to SME or SME2 instructions.

## Important APIs/Data Structures
- Key intrinsics/builtins: `__arm_streaming`, `svmin_x`, `svptrue_b8`, `svmax_x`, `svint8_t`, `svint16_t`, `svint32_t`, `svint64_t`, `svuint8_t`, `svuint16_t`, and related calls.
- Attribute surface: `__arm_streaming`.

## Control Flow
- The code is intentionally straight-line so the compiler pass under test, rather than C-level branching, dominates the observed behaviour.

## Dependencies
- Includes: `arm_sme.h`.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- DejaGNU integration: `/* { dg-final { scan-assembler-times {\tsclamp\tz0\.b, z2\.b, z3\.b\n} 1 } } */`, `/* { dg-final { scan-assembler-times {\tsclamp\tz0\.h, z2\.h, z3\.h\n} 1 } } */`, `/* { dg-final { scan-assembler-times {\tsclamp\tz0\.s, z2\.s, z3\.s\n} 1 } } */`, `/* { dg-final { scan-assembler-times {\tsclamp\tz0\.d, z2\.d, z3\.d\n} 1 } } */`, and additional scan rules.
- External call surface: `TYPE`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.

## Test/Build Signals
- Compiler options: `// { dg-options "-O" }`.
- Assembly checks: 9 DejaGNU scan or body-check directive(s) validate the generated output.
