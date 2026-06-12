# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zbs-bext.c

## Purpose
Exercises single-bit set/clear/invert/extract idioms for the Zbs extension, including immediate forms, masking corner cases, and a few regressions where extra masking or missed combines used to appear in the generated code.

## Important APIs/Data Structures
- Test entry points: `foo0, foo1, bext64_1, bext64_2, bext64_3, bext64_4`.
- Data shape is intentionally simple so code-generation differences are attributable to target options rather than library behavior.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 4 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64gc_zbs -mabi=lp64`.
- Harness mode and gating: `/* { dg-do compile } */, /* { dg-skip-if "" { *-*-* } { "-O0" "-Og" } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times "bexti\t" 1 } } */, /* { dg-final { scan-assembler-times "bext\t" 5 } } */, /* { dg-final { scan-assembler-times "xori\t|seqz\t" 1 } } */, /* { dg-final { scan-assembler-times "addi\t" 1 } } */, and 2 more`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64gc_zbs -mabi=lp64" } */`
- `/* { dg-skip-if "" { *-*-* } { "-O0" "-Og" } } */`
- `/* { dg-final { scan-assembler-times "bexti\t" 1 } } */`
- `/* { dg-final { scan-assembler-times "bext\t" 5 } } */`
- `/* { dg-final { scan-assembler-times "xori\t|seqz\t" 1 } } */`
- `/* { dg-final { scan-assembler-times "addi\t" 1 } } */`
- `/* { dg-final { scan-assembler-times "neg\t" 1 } } */`
- `/* { dg-final { scan-assembler-not {\mandi} } } */`
