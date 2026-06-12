# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/xtheadint-push-pop.c

## Purpose
Targets T-Head interrupt or push/pop prologue generation. The file's inline asm clobbers are there purely to force a stack frame shape that should compress into the extension's special save/restore instructions.

## Important APIs/Data Structures
- Test entry points: `func_default, interrupt`.
- Other GCC attributes in play: `interrupt`.
- External integration points referenced directly: `f`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv32gc_xtheadint -mabi=ilp32d, -march=rv64gc_xtheadint -mabi=lp64d`.
- Harness mode and gating: `/* { dg-do compile } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times {\mth\.ipush\M} 2 { target { rv32 } } } } */, /* { dg-final { scan-assembler-times {\mth\.ipop\M} 2 { target { rv32 } } } } */, /* { dg-final { scan-assembler-not {\mth\.ipush\M} { target { rv64 } } } } */, /* { dg-final { scan-assembler-not {\mth\.ipop\M} { target { rv64 } } } } */`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv32gc_xtheadint -mabi=ilp32d" { target { rv32 } } } */`
- `/* { dg-options "-march=rv64gc_xtheadint -mabi=lp64d" { target { rv64 } } } */`
- `/* { dg-final { scan-assembler-times {\mth\.ipush\M} 2 { target { rv32 } } } } */`
- `/* { dg-final { scan-assembler-times {\mth\.ipop\M} 2 { target { rv32 } } } } */`
- `/* { dg-final { scan-assembler-not {\mth\.ipush\M} { target { rv64 } } } } */`
- `/* { dg-final { scan-assembler-not {\mth\.ipop\M} { target { rv64 } } } } */`
