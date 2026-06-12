# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zalrsc.c

## Purpose
Checks that atomic exchange lowering uses the `zalrsc` LR/SC instruction pair directly. The test focuses on keeping the generated sequence tight and free of redundant moves.

## Important APIs/Data Structures
- Test entry points: `lr_sc`.
- Data shape is intentionally simple so code-generation differences are attributable to target options rather than library behavior.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64imfd_zalrsc -mabi=lp64`.
- Harness mode and gating: `/* { dg-do compile } */, /* { dg-skip-if "" { *-*-* } {"-O0"} } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times {\mlr.w} 1 } } */, /* { dg-final { scan-assembler-times {\msc.w} 1 } } */, /* { dg-final { scan-assembler-not {"mv\t"} } } */`.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64imfd_zalrsc -mabi=lp64" } */`
- `/* { dg-skip-if "" { *-*-* } {"-O0"} } */`
- `/* { dg-final { scan-assembler-times {\mlr.w} 1 } } */`
- `/* { dg-final { scan-assembler-times {\msc.w} 1 } } */`
- `/* { dg-final { scan-assembler-not {"mv\t"} } } */`
