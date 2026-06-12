# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/xtheadfmv-fmv.c

## Purpose
Exercises instruction selection or feature-macro exposure for a T-Head RISC-V extension. Most files are compact wrappers chosen to produce one distinctive instruction family so the assembler scans can detect backend drift quickly.

## Important APIs/Data Structures
- Test entry points: `ll2d, d2ll`.
- Data shape is intentionally simple so code-generation differences are attributable to target options rather than library behavior.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv32gc_xtheadfmv -mabi=ilp32d`.
- Harness mode and gating: `/* { dg-do compile { target { rv32 } } } */, /* { dg-skip-if "" { *-*-* } { "-O0" "-Os" "-Oz"} } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler {\mfmv\.w.x\M} } } */, /* { dg-final { scan-assembler "th.fmv.hw.x" } } */, /* { dg-final { scan-assembler {\mfmv\.x.w\M} } } */, /* { dg-final { scan-assembler "th.fmv.x.hw" } } */, and 4 more`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile { target { rv32 } } } */`
- `/* { dg-options "-march=rv32gc_xtheadfmv -mabi=ilp32d" } */`
- `/* { dg-skip-if "" { *-*-* } { "-O0" "-Os" "-Oz"} } */`
- `/* { dg-final { scan-assembler {\mfmv\.w.x\M} } } */`
- `/* { dg-final { scan-assembler "th.fmv.hw.x" } } */`
- `/* { dg-final { scan-assembler {\mfmv\.x.w\M} } } */`
- `/* { dg-final { scan-assembler "th.fmv.x.hw" } } */`
- `/* { dg-final { scan-assembler-not "\tsw\t" } } */`
- `/* { dg-final { scan-assembler-not "\tfld\t" } } */`
- `/* { dg-final { scan-assembler-not "\tfsd\t" } } */`
- `/* { dg-final { scan-assembler-not "\tlw\t" } } */`
