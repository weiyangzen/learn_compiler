# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/keyword_macros_1.c

## Purpose
parser and language-compatibility test for SME keyword spellings in strict C90 mode.

## Important APIs/Data Structures
- Key intrinsics/builtins: `void`, `__arm_streaming`, `__arm_streaming_compatible`, `__arm_in`, `__arm_out`, `__arm_inout`, `__arm_preserves`, `__arm_new`, `__arm_locally_streaming`.
- Attribute surface: `__arm_streaming`, `__arm_streaming_compatible`, `__arm_in("za")`, `__arm_out("za")`, `__arm_inout("za")`, `__arm_preserves("za")`, `__arm_new("za")`, `__arm_locally_streaming`.

## Control Flow
- The code is intentionally straight-line so the compiler pass under test, rather than C-level branching, dominates the observed behaviour.

## Dependencies
- Dependencies are mostly implicit in the GCC testsuite harness and the AArch64 SME-enabled target configuration.

## Integration Points
- External call surface: `f3`, `f4`, `f5`, `f6`.

## Risks
- ZA-sharing annotations are easy to miscompile because correctness depends on invisible architectural state in addition to ordinary registers.

## Test/Build Signals
- Compiler options: `/* { dg-options "-std=c90 -pedantic-errors" } */`.
