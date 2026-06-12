# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/xtheadcondmov-bug.c

## Purpose
Covers conditional-move lowering for the `xtheadcondmov` extension. The wrappers encode equality, nonzero, register, and immediate variants so instruction selection can be pinned to the expected `th.mveqz` or `th.mvnez` forms.

## Important APIs/Data Structures
- Test entry points: `foo`.
- Data shape is intentionally simple so code-generation differences are attributable to target options rather than library behavior.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 1 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64gc_xtheadcondmov -mabi=lp64d -O2`.
- Harness mode and gating: `/* { dg-do compile { target { rv64 } } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times {\msext\.w\M} 1 } } */`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile { target { rv64 } } } */`
- `/* { dg-options "-march=rv64gc_xtheadcondmov -mabi=lp64d -O2" } */`
- `/* { dg-final { scan-assembler-times {\msext\.w\M} 1 } } */`
