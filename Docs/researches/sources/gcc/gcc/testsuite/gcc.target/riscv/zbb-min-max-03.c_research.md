# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zbb-min-max-03.c

## Purpose
Exercises instruction selection for the standard Zbb bit-manip extension. Each file encodes a small arithmetic, rotate, compare, or boolean idiom chosen to collapse into one or a few Zbb mnemonics with stable scan expectations.

## Important APIs/Data Structures
- Test entry points: `f, f2, f3`.
- Data shape is intentionally simple so code-generation differences are attributable to target options rather than library behavior.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 3 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64gc_zba_zbb -mabi=lp64d`.
- Harness mode and gating: `/* { dg-do compile } */, /* { dg-skip-if "" { *-*-* } { "-O0" } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times "max\t" 1 } } */, /* { dg-final { scan-assembler-not "li\t" } } */, /* { dg-final { scan-assembler-times "maxu\t" 1 } } */, /* { dg-final { scan-assembler-times "minu\t" 1 } } */, and 2 more`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64gc_zba_zbb -mabi=lp64d" } */`
- `/* { dg-skip-if "" { *-*-* } { "-O0" } } */`
- `/* { dg-final { scan-assembler-times "max\t" 1 } } */`
- `/* { dg-final { scan-assembler-not "li\t" } } */`
- `/* { dg-final { scan-assembler-times "maxu\t" 1 } } */`
- `/* { dg-final { scan-assembler-times "minu\t" 1 } } */`
- `/* { dg-final { scan-assembler-not {\mzext\.w\M} } } */`
- `/* { dg-final { scan-assembler-not {\msext\.w\M} } } */`
