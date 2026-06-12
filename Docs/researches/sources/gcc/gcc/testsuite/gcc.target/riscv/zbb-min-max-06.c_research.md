# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zbb-min-max-06.c

## Purpose
Exercises instruction selection for the standard Zbb bit-manip extension. Each file encodes a small arithmetic, rotate, compare, or boolean idiom chosen to collapse into one or a few Zbb mnemonics with stable scan expectations.

## Important APIs/Data Structures
- Test entry points: `smin_si3, smax_si3, umin_si3, umax_si3`.
- Data shape is intentionally simple so code-generation differences are attributable to target options rather than library behavior.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 4 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64gc_zbb -mabi=lp64d -O2`.
- Harness mode and gating: `/* { dg-do compile } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times {\mmin\t} 1 } } */, /* { dg-final { scan-assembler-times {\mmax\t} 1 } } */, /* { dg-final { scan-assembler-times {\mminu} 1 } } */, /* { dg-final { scan-assembler-times {\mmaxu} 1 } } */, and 1 more`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64gc_zbb -mabi=lp64d -O2" } */`
- `/* { dg-final { scan-assembler-times {\mmin\t} 1 } } */`
- `/* { dg-final { scan-assembler-times {\mmax\t} 1 } } */`
- `/* { dg-final { scan-assembler-times {\mminu} 1 } } */`
- `/* { dg-final { scan-assembler-times {\mmaxu} 1 } } */`
- `/* { dg-final { scan-assembler-not {\msext\.w\M} } } */`
