# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zbs-ext-2.c

## Purpose
Exercises single-bit set/clear/invert/extract idioms for the Zbs extension, including immediate forms, masking corner cases, and a few regressions where extra masking or missed combines used to appear in the generated code.

## Important APIs/Data Structures
- Test entry points: `foo, foo2`.
- Notable types/data structures: `unsigned`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64gc_zbb_zbs -mabi=lp64`.
- Harness mode and gating: `/* { dg-do compile } */, /* { dg-skip-if "" { *-*-* } { "-O0" "-Og" "-Os" "-Oz" } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-not "sll\t" } } */, /* { dg-final { scan-assembler-times "bset\t" 2 } } */, /* { dg-final { scan-assembler-times "andi\t" 1 } } */, /* { dg-final { scan-assembler-times "andn\t" 1 } } */, and 2 more`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64gc_zbb_zbs -mabi=lp64" } */`
- `/* { dg-skip-if "" { *-*-* } { "-O0" "-Og" "-Os" "-Oz" } } */`
- `/* { dg-final { scan-assembler-not "sll\t" } } */`
- `/* { dg-final { scan-assembler-times "bset\t" 2 } } */`
- `/* { dg-final { scan-assembler-times "andi\t" 1 } } */`
- `/* { dg-final { scan-assembler-times "andn\t" 1 } } */`
- `/* { dg-final { scan-assembler-times "li\t" 1 } } */`
- `/* { dg-final { scan-assembler-times "ret" 2 } } */`
