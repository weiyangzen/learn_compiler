# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zbs-if_then_else-02.c

## Purpose
Exercises single-bit set/clear/invert/extract idioms for the Zbs extension, including immediate forms, masking corner cases, and a few regressions where extra masking or missed combines used to appear in the generated code.

## Important APIs/Data Structures
- Test entry points: `foo, main`.
- Notable types/data structures: `S`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 5 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64gc_zbb_zbs -mabi=lp64d -flto`.
- Harness mode and gating: `/* { dg-do link { target { rv64 } } } */, /* { dg-skip-if "" { *-*-* } { "-O0" "-Og" "-O1" } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do link { target { rv64 } } } */`
- `/* { dg-options "-march=rv64gc_zbb_zbs -mabi=lp64d -flto" } */`
- `/* { dg-skip-if "" { *-*-* } { "-O0" "-Og" "-O1" } } */`
