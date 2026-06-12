# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/clamp_4.c

## Purpose
optimizer/code-generation test that checks clamp idiom lowering to SME or SME2 instructions.

## Important APIs/Data Structures
- Key intrinsics/builtins: `__arm_streaming`, `svminnm_x`, `svptrue_b8`, `svmaxnm_x`, `svfloat16_t`, `svfloat32_t`, `svfloat64_t`.
- Attribute surface: `__arm_streaming`.

## Control Flow
- The code is intentionally straight-line so the compiler pass under test, rather than C-level branching, dominates the observed behaviour.

## Dependencies
- Includes: `arm_sme.h`.
- Target toggles: `#pragma GCC target "+sme2"`.
- The test depends on the AArch64 backend honoring per-function or per-file target-feature changes, which is central to the scenario being checked.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- DejaGNU integration: `/* { dg-final { scan-assembler-times {\tfclamp\tz0\.h, z2\.h, z3\.h\n} 1 } } */`, `/* { dg-final { scan-assembler-times {\tfclamp\tz0\.s, z2\.s, z3\.s\n} 1 } } */`, `/* { dg-final { scan-assembler-times {\tfclamp\tz0\.d, z2\.d, z3\.d\n} 1 } } */`, `/* { dg-final { scan-assembler-times {\tmovprfx\tz0, z1\n} 3 } } */`.
- External call surface: `TYPE`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.

## Test/Build Signals
- Compiler options: `// { dg-options "-O" }`.
- Assembly checks: 4 DejaGNU scan or body-check directive(s) validate the generated output.
