# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zbb-min-max-04.c

## Purpose
Exercises instruction selection for the standard Zbb bit-manip extension. Each file encodes a small arithmetic, rotate, compare, or boolean idiom chosen to collapse into one or a few Zbb mnemonics with stable scan expectations.

## Important APIs/Data Structures
- Test entry points: `remove_one_fast, remove_one_fast2`.
- Data shape is intentionally simple so code-generation differences are attributable to target options rather than library behavior.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 2 loop construct(s), 2 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-O2 -march=rv64gc_zicond_zbb -mabi=lp64d`.
- Harness mode and gating: `/* { dg-do compile } */, /* { dg-skip-if "" { *-*-* } { "-finline-functions" "-funroll-loops" "-ftracer" } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times "max\t" 1 } } */, /* { dg-final { scan-assembler-times "czero.nez" 2 } } */, /* { dg-final { scan-assembler-times "czero.eqz" 2 } } */, /* { dg-final { scan-assembler-times "min\t" 1 } } */`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-O2 -march=rv64gc_zicond_zbb -mabi=lp64d" } */`
- `/* { dg-skip-if "" { *-*-* } { "-finline-functions" "-funroll-loops" "-ftracer" } } */`
- `/* { dg-final { scan-assembler-times "max\t" 1 } } */`
- `/* { dg-final { scan-assembler-times "czero.nez" 2 } } */`
- `/* { dg-final { scan-assembler-times "czero.eqz" 2 } } */`
- `/* { dg-final { scan-assembler-times "min\t" 1 } } */`
