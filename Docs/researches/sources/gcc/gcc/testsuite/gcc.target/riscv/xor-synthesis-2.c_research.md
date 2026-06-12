# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/xor-synthesis-2.c

## Purpose
Tests immediate-xor synthesis on RV64 bitmanip-enabled targets. Each wrapper uses one hard-coded xor mask chosen to encourage a particular combination of `binvi`, `not`, `rori`, or `xori` in the final instruction sequence.

## Important APIs/Data Structures
- Test entry points: `foo`.
- Data shape is intentionally simple so code-generation differences are attributable to target options rather than library behavior.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64gb -mabi=lp64d`.
- Harness mode and gating: `/* { dg-do compile { target { rv64 } } } */, /* { dg-skip-if "" { *-*-* } { "-O0" "-O1" "-Og" } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times "\\sbinvi\t" 2 { xfail *-*-* } } } */, /* { dg-final { scan-assembler-times "\\sxori\t" 1 { xfail *-*-* } } } */`.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile { target { rv64 } } } */`
- `/* { dg-options "-march=rv64gb -mabi=lp64d" } */`
- `/* { dg-skip-if "" { *-*-* } { "-O0" "-O1" "-Og" } } */`
- `/* { dg-final { scan-assembler-times "\\sbinvi\t" 2 { xfail *-*-* } } } */`
- `/* { dg-final { scan-assembler-times "\\sxori\t" 1 { xfail *-*-* } } } */`
